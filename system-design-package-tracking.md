# Design package tracking: the system design interview breakdown

**The prompt:** "Design the tracking system behind a parcel's journey: every scan anywhere in the world updates the customer's status, and people check it constantly."

The trap is drawing a status table. The interviewer wants the **event ordering problem** (scans arrive late and out of order), the **event model** (append-only, not overwrite), and the **read fan-out** (customers refresh the page ten times an hour).

## 1. Clarify in one breath
- Many carriers and warehouses push scan events: "picked up", "in transit", "out for delivery", "delivered" — each with a timestamp, location and a lot of noise.
- Scans can arrive **late** (offline scanners) and **out of order**. The customer-visible status is the furthest-along valid milestone.
- Read-heavy: a customer awaiting a parcel polls the page many times a day; carriers retry webhooks.
- The API also sends notifications on milestone changes.

## 2. The event model
- The truth is an **append-only event log** per parcel: `(event_id, parcel_id, carrier, type, location, carrier_timestamp, received_at)`.
- **Deduplicate** on `(parcel_id, carrier, carrier_event_id)` or a hash of the payload; carrier retries are common and must not multiply the timeline.
- The parcel row holds the **projected status**, computed by a state machine: status only moves forward. "Delivered" at 09:00 arriving after "out for delivery" at 08:00 is fine; an "in transit" scan with an older timestamp arriving late does **not** roll back "delivered".
- Never delete events. Corrections are new events with a `correction_of` pointer; the carrier's mistake is part of the story if the customer disputes.

## 3. Ingest path
1. Carrier **webhooks** hit a collector endpoint that only validates and appends to a queue (Kafka), answering 200 immediately. Carrier retry storms are absorbed by the queue, not the API.
2. A **stream job** dedupes, runs the state machine per parcel (keyed by parcel_id so ordering per parcel is preserved), updates the projected read model, and emits a change event if the status actually changed.
3. **Notification service** consumes change events: only milestone changes (out for delivery, delivered, exception) notify the customer, not every scan. Rate-limit push per parcel to be kind.
4. **Polling fallback** for carriers that cannot webhook: a poller per carrier with a cursor; missed scans recovered by timestamp.

## 4. Read path
- Customer tracker page reads the **projected parcel row + timeline from a cache**: `GET /parcels/{id}` returns status, last location, ETA, and the event list. Cache with a short TTL (30s) — a refresh loop from 1M customers is the normal case.
- After a status change the stream job invalidates the cache entry; the origin is the read model (a sharded store by parcel id), not the event log.
- **Internal views** (warehouse dashboards, customer service) query the read model by status and location. Those are a different index, built from the stream itself.
- Notification preferences per customer (SMS, email, push) live with the parcel so a channel decision is made once, not on every scan.

## 5. What they push on
- **"A scan arrives after 'delivered'."** The state machine ignores backwards transitions. Show how you order: by the **carrier's timestamp** for semantics, but with a rule that a milestone never regresses; and flag inconsistent timestamps in logs.
- **"Same scan twice."** Dedup key above. Idempotent projection — applying the same event twice is a no-op on the projected row.
- **"Carrier goes offline for a day then dumps 50k scans."** The queue absorbs the burst; the stream job processes per-parcel sequentially so the state machine finishes at the furthest milestone.
- **"The tracker page is hammered."** Cache + short TTL + invalidation. And the answer to "what if the cache is down": read model survives, it is a read-scaling problem, not a correctness one.

## The 30-second close
An append-only event log per parcel with deduplication on carrier event id, a per-parcel state machine that only moves forward, a projected read model cached with a short TTL and invalidated on change, and notifications triggered only by real milestone changes — with webhooks that only enqueue.

## What interviewers mark you down for
- Overwriting a single `status` column instead of an event log; the timeline is what customers dispute.
- Trusting arrival order for a global network of scanners.
- Notifying on every scan.
- No story for carrier webhook retries, which is the first thing every carrier does to you.
