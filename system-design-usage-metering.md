# Design usage metering and billing: the system design interview breakdown

**The prompt:** "Design the system that counts API calls for every customer and bills them at the end of the month. A customer must never be charged for a request they did not make, and no usage may be lost if a service crashes."

The shape is **an exactly-once accounting problem over an at-least-once event stream**, with a customer-visible invoice at the end. Say that sentence first.

## 1. Clarify in one breath
- Every API request produces a usage event (customer, endpoint, units, timestamp, idempotency key).
- 100k events/second at peak; monthly invoice with line items per metric (calls, GB stored, seats).
- Requirements: no double-charge, no lost usage, near-real-time usage dashboard (minutes), invoice computed from immutable records.
- Pricing tiers and free quotas are config, not code.

## 2. The request path only emits an event
- The gateway/API service writes `(event_id, customer_id, metric, quantity, ts)` to a durable log (Kafka) - fire-and-forget with a local buffer, never a synchronous billing call. Billing is down, requests still work.
- `event_id` is generated at the edge (UUID or `request_id`); it is the key that makes retries safe downstream.
- The gateway does not aggregate; the log is the source of truth and can be replayed.

## 3. Aggregate with idempotent windows
- A stream job consumes the log and aggregates into **per-customer, per-metric, per-minute counters** (state in a warehouse table or a keyed store). Late events within a watermark (say 5 minutes) are folded into the same window; beyond that, into a correction record.
- Dedupe on `event_id` in the window: keep the event ids seen per window (a bloom filter or a set in the window state) - a log redelivery after a crash cannot double-count.
- The aggregated rows are written once per window with a unique key `(customer, metric, window_start)` - an upsert that replaces, not appends, so a replay recomputes the same value.

## 4. The invoice is computed from closed windows, never live counters
- At month end (plus a grace period for late events), the billing job reads only **closed** windows, applies the pricing rules (tiers, free quota, committed-use discount), and produces invoice line items.
- Each invoice line stores the windows and the pricing version it used. If a customer disputes a line, you can replay the same windows and show the arithmetic - that audit trail is the point of separating metering from invoicing.
- A daily "shadow invoice" runs mid-month so the customer dashboard number and the final invoice do not disagree wildly.

## 5. Corrections and credits
- When late or adjusted usage arrives after close, do not mutate the closed window; append an **adjustment record** that references the original window. Next invoice shows usage plus adjustments as separate lines.
- A credit is an adjustment too, with a reason code and an approver - billing is a ledger, never an UPDATE.

## 6. Follow-ups you should expect
- *"The aggregation job crashes after processing but before committing."* Consumer offsets commit after the window write with the same unique key; replay re-writes the same window value. Idempotent sink makes at-least-once safe.
- *"A customer sends 1M requests in a minute - hot key."* Shard the aggregation by `hash(customer_id) % N` and sum at read time; or pre-aggregate in the gateway per instance and emit one record per instance per second for high-volume customers.
- *"How do you handle pricing changes mid-month?"* Store the price version and effective dates; the invoice job applies the version valid at each window timestamp, or the contract's proration rule.
- *"How do you prove the number is right?"* Reconciliation: total events in the log for a customer-day vs total metered units; alert on drift. Show the query.
- *"Why not count in the database on every request?"* Contention on one row per customer and a synchronous dependency on billing; the log + windowed aggregation is the same result without it.

## 7. What good sounds like
"The gateway emits usage events with an event id to a log. A stream job dedupes on event id and upserts per-minute windows keyed by (customer, metric, minute), so replays are free. Billing reads only closed windows, applies a versioned pricing config, and writes invoice lines that keep the references for audit. Late usage becomes an adjustment line, never an update, and a daily reconciliation compares log totals with metered units."
