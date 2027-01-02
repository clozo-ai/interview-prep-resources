# Design a fitness tracking backend: the system design interview breakdown

**The prompt:** "Design the backend behind a fitness app and wearable: the watch uploads heart rate, steps and workout GPS every few minutes; the phone shows today's activity, weekly trends and a social feed. Handle sync from offline devices."

The interview is about **ingest from unreliable wearables, idempotent batch sync, and deriving a daily rollup that is cheap to read**.

## 1. Clarify in one breath
- Actors: wearable (sensor stream, intermittent Bluetooth), phone app (syncs over WiFi/cellular), backend ingest, analytics, social feed.
- Objects: `sample` (user_id, device_id, type, ts, value), `workout` (session with GPS polyline), `daily_rollup` (steps, active minutes, kcal), `goal`.
- Targets: a watch buffering 6 hours offline uploads in one batch on reconnect; today's step count visible within a minute of sync; 5M users, ~10k devices syncing per minute at peak.

## 2. Sync protocol: the device is the source of truth
- The wearable writes samples to local storage with a monotonically increasing sequence number. On sync it sends `(device_id, last_seq, batch)` — the server acknowledges the highest seq it has durably stored, and the device trims its buffer. Retries resend the same batch, so the server deduplicates on `(device_id, seq)` or `(user_id, type, ts)`.
- Batches can be out of order and partial: a phone in airplane mode for a day uploads yesterday's runs today. Store raw samples keyed by timestamp and never assume append-only arrival order.
- Large GPS tracks upload separately from the scalar stream so a failed track upload doesn't block step counts. Compress GPS as delta-encoded lat/lng points, not JSON of floats.

## 3. Storage: scalar samples vs GPS
- Heart rate is 1 sample per 1–5s, steps per minute, so per-user volume is millions of rows a year. Store in a time-series/columnar store partitioned by `(user, day)` with TTL: keep raw HR 90 days, downsample to minute averages for a year, delete beyond.
- Workout GPS is small in row count but bigger per row; keep it as an immutable blob (object store, one object per workout) with metadata (distance, duration, avg HR, pace splits) extracted to a searchable table. The map view fetches the blob.
- A per-device `sync_state` row tracks `last_seq`, `last_sync_at`, app version.

## 4. Rollups: compute once, read everywhere
- Today's screen must not query raw HR. Maintain a `daily_rollup` per `(user, date)` updated by the ingest pipeline: receive batch → append raw → upsert rollup incrementally (sum steps, active minutes from HR zone rules, kcal model). A nightly job finalises yesterday's rollup and reconciles anomalies (e.g. 50,000 steps in a minute → device glitch).
- If a late batch arrives for an already-finalised day, recompute that day's rollup from raw, version it, and update weekly trends lazily — don't fan out a recompute of the whole history.

## 5. Goals, streaks and the social feed
- Goals are evaluated against the rollup when the rollup updates: hitting 10k steps emits a domain event that updates the streak counter and pushes to the feed. Streak logic must be idempotent per day — the same day's goal completion must not extend the streak twice.
- The social feed is a fan-out-on-write for active users (post a summary row to followers' timelines) and fan-out-on-read for celebrities. Feed entries reference the workout blob, never inline it.

## 6. What the interview is really checking
- Idempotent, resumable device sync with server-side acknowledgement of sequence.
- Out-of-order and late-arriving samples handled by keying on timestamp.
- Cheap reads via rollups; recompute path for late data.
- Separation of heavy blobs from queryable metadata.

**Trade-offs to name:** device as source of truth (works offline, needs dedupe) vs server reconciliation; raw retention 90 days vs forever (cost); fan-out-on-write feed (fast reads, write amplification) vs on-read (cheap writes, slow feed); rollup incrementally (fast, drift risk) vs recompute nightly (accurate, expensive).

## 7. Follow-up that separates candidates
"A user switches phones and the new phone pairs with the same watch; steps double-count for an hour." Answer: dedupe is on the sample key `(user_id, type, ts)` not `(device_id, seq)` alone, and the rollup upserts from raw after dedupe. Devices that share a user are merged into one sample timeline; the seq acknowledgement is per device so the second phone can't re-ack the first phone's buffer.

## 8. The 60-second summary
Wearable buffers and syncs with seq-acknowledged idempotent batches → raw samples in time-series keyed by user/day → incremental daily rollups with nightly reconcile → GPS as immutable blobs with metadata rows → goals/streaks as idempotent domain events.
