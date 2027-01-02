# Design a toll collection system: the system design interview breakdown

**The prompt:** "Design electronic toll collection for a highway network. Cars pass gantries at 120 km/h and are billed later, or pay at a barrier."

The interview is about **reading a fast-moving identifier**, **matching reads to accounts offline-tolerant**, and **billing you can defend to a driver who disputes the charge**.

## 1. Clarify in one breath
- Actors: driver (transponder or plate-only), toll authority, payment processor, enforcement (fines).
- Objects: `gantry`, `passage_event`, `vehicle`, `transponder`, `account`, `trip`, `invoice`, `dispute`.
- Targets: a passage costs seconds on the road and is billed within minutes to hours; no passage billed twice; a disputed trip can be reconstructed from raw reads.

## 2. At the gantry: read locally, decide never
- A gantry has antennas (DSRC/RFID), plate cameras and a lidar/radar trigger. Each vehicle crossing produces a `passage_event`: gantry id, lane, timestamp (GPS-disciplined clock), transponder id if any, plate image key, confidence.
- The gantry does **no billing**. It batches events and uploads over a store-and-forward link; if the network drops, events queue on disk with a local monotonic sequence and upload later. Late events are normal, not an error.
- Exactly-once is achieved downstream: event id = `hash(gantry_id, seq)`; ingest is an upsert keyed by event id, idempotent to replays.
- Duplicate reads at the same gantry within a window (the same vehicle seen twice by two antennas) are collapsed by `(gantry_id, transponder_or_plate, time bucket)`.

## 3. Identifying the vehicle
- Transponder first: a valid tag returns its id and status. Fall back to automatic plate recognition when no tag is read, using an image quality score; low-confidence plates go to a review queue or are billed to the registered keeper with a photo link.
- A vehicle is `transponder_id` bound to a `plate` bound to an `account`, with effective dates. At billing time, resolve the identity **as of the passage timestamp**, not as of now — tags get reassigned.

## 4. Matching passages into trips
- Consecutive passages on the network are grouped into a `trip` by vehicle and time gaps: an entry gantry then an exit gantry within a plausible travel time gives a distance-based toll; missing exit means the maximum-fare rule for that entry, flagged as `defaulted` so it can be refunded when the exit read arrives late.
- Enforce one active trip per vehicle at a time; a late arrival that fits an existing trip is appended and the invoice recomputed before it is closed, after that an adjustment credit is issued instead.

## 5. Billing and money
- Toll rules are data: per gantry-pair tariff by vehicle class, time-of-day multipliers, caps per day. Effective-dated and versioned; the trip stores the tariff version it was priced with.
- Invoices are produced by a periodic job per account, idempotent on `(account_id, period)`. Payments settle through a ledger keyed by invoice and attempt; a repeated card charge returns the same entry.
- Low-balance accounts pre-authorise or top up from a stored payment method; a failed payment becomes a dunning state machine that only escalates to a fine after the notice window.

## 6. Disputes and audit
- Every charge links back to raw passage events and image keys. A dispute is a case with the trip, the evidence, and an agent decision; the ledger entry is reversed, never deleted.
- Keep raw events immutable in cheap storage for the legal retention period; the billing tables are projections that can be rebuilt.

**Trade-offs to name:** gantry-local buffering (survives outages, late data) vs real-time streaming (instant billing, fails with the link); transponder-first vs plate-first (cost vs accuracy); default maximum fare (revenue integrity) vs waiting for the exit read (customer fairness).

## 7. Follow-up that separates candidates
"A driver is billed twice for the same trip because the exit gantry replayed its queue after a 6-hour outage." Answer: idempotent ingest on event id, trips recomputed only while open, closed trips adjusted by credit — and an alert when a gantry's replayed sequence overlaps already-ingested ranges.

Full breakdown in the repo: `system-design-toll-collection.md`.
