# Design a smart meter data platform: the system design interview breakdown

**The prompt:** "Design the backend for an electricity utility with 5 million smart meters: meters send usage readings every 15 minutes, customers see usage and bills, and the grid team gets alerts on outages. Never lose a reading."

The interview is about **an append-only time-series ingest that is always late, and the awkward truth that the bill is computed twice — once as an estimate and once as a settlement**.

## 1. Clarify in one breath
- Actors: meter (constrained device, flaky WAN), gateway/concentrator, ingest service, time-series store, billing engine, customer app, grid ops dashboard.
- Objects: `meter` (id, customer, tariff), `reading` (meter_id, timestamp, kWh, quality flag), `interval` (15-minute bucket), `bill`, `outage_event`.
- Targets: ingest 5M meters × 96 readings/day ≈ 5,600 readings/s average, ~10k/s at the 15-min boundary spike; readings arrive up to 48h late; customer app shows "today's usage" within minutes.

## 2. Ingest: meters are behind NAT, so they push
- Meters talk MQTT or HTTP to a concentrator. The concentrator buffers and forwards batches with at-least-once delivery; the meter keeps a local ring buffer of the last few days so a WAN outage is backfilled, not lost.
- Every reading carries `(meter_id, timestamp)` as its natural key. Ingest deduplicates on it — meters retry and gateways redeliver, so the same reading *will* arrive three times. Idempotent upsert on the natural key is the whole game.
- Partition the ingest stream by `meter_id` so all readings for a meter are ordered and processed by the same consumer; a per-meter watermark tells you how late the stream is.

## 3. Storage: time-series, compressed, append-mostly
- Readings live in a time-series store partitioned by **time (day)** and clustered by `meter_id`. A columnar engine compresses 15-minute floats to a fraction of raw size. You rarely query "one reading" — you query "this meter for a month" or "this substation for an hour".
- Keep raw readings for billing disputes (years), downsample to hourly for long-range dashboards, and keep a separate `latest_state` row per meter for the app's "current usage" tile so the dashboard never scans the archive.
- Late readings **amend** the interval: an out-of-order reading for yesterday's 14:00 slot overwrites that bucket and marks the day `dirty` for re-billing.

## 4. Outage detection is the hard part
- A missing reading is not an outage — the meter may be offline or the gateway down. Correlate: if ≥N meters on the same transformer/substation stop reporting within the same window, that is an outage candidate; one silent meter is a device fault ticket.
- Keep a per-substation "reporting ratio" in a sliding window. Drop below a threshold for 2 intervals → open `outage_event`, notify grid ops and optionally the app ("we know, we're on it"). Closing is the reverse; the event carries `started_at`, `restored_at`, affected meter count.
- Use a streaming job with keyed state per substation for this; polling a database every minute would work at small scale and fall over at 5M meters.

## 5. Billing: estimate now, settle later
- Bills run monthly: sum intervals, apply tariff (time-of-use bands, standing charge, tax). Because readings arrive late, a provisional bill is computed from whatever is present and **estimated** for missing intervals from the meter's own recent history.
- When late readings arrive, recompute the affected days and issue a **settlement adjustment** on the next bill — never silently edit a bill a customer already saw. Store the bill snapshot (inputs, tariff version, computed amount) so it is reproducible.
- Billing is an idempotent batch keyed by `(customer, billing_period, version)`; a re-run with new data creates version n+1, not a duplicate charge.

## 6. What the interview is really checking
- Idempotent time-series ingest keyed on `(meter, timestamp)`, with a late-data watermark.
- Missing data ≠ outage: correlation by topology (substation) to cut false alarms.
- Bill versioning and settlement instead of mutating history.
- Storage separation: raw archive, downsampled rollups, latest-state cache.

**Trade-offs to name:** at-least-once + idempotent upsert (simple, needs dedupe) vs exactly-once (harder, no real gain); storing raw forever vs aggregates (disputes need raw); real-time stream alerts vs periodic batch scan (latency vs simplicity); push from meter vs poll (meters are behind NAT, so push).

## 7. Follow-up that separates candidates
"The customer app shows 40 kWh for today at 10am, then drops to 28 kWh at 11am. Is that a bug?" Answer: no — the first number included estimates or a gateway batch that was later corrected when the meter's own buffered readings arrived; show "estimated" vs "final" per day in the UI, and only amend the visible figure downward when the authoritative reading landed. Hiding it destroys trust; labelling it keeps it.

## 8. The 60-second summary
Concentrator → dedup on natural key → partitioned time-series store → substation-correlated outage detector → versioned billing with provisional estimate and later settlement → app reads latest-state and rollups, never the raw archive.
