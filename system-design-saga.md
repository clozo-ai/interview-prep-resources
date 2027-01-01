# Design a checkout that spans orders, payments and inventory: the system design interview breakdown

**The prompt:** "A user clicks Place Order. You have to reserve inventory, charge the card and write the order — across three services, each with its own database. Design it."

The trap is to reach for two-phase commit and call it done. The interview is about what happens when service #2 says no after service #1 already said yes.

## 1. Clarify in one breath
- Three services, three databases: orders, payments, inventory. No shared DB, no distributed transactions available (or available but expensive).
- A user waits, say, 2 seconds for a response; the rest can be asynchronous.
- Money is involved: a charge that succeeds must always have an order; a failed order must never leave a charge behind.
- At-least-once delivery everywhere — so every step has to be idempotent.

## 2. The shape that survives the follow-ups
**Saga, not 2PC.** A saga is a sequence of local transactions; each one publishes an event, and every step has a compensating action.

**Orchestrated saga (the one to draw first).**
1. `OrderService` creates the order as `PENDING` and writes a `saga_id` (idempotency key from the client).
2. It calls `InventoryService.Reserve(order_id)` — a local transaction that writes a reservation row with a TTL (e.g. 10 minutes). Compensation: `ReleaseReservation`.
3. It calls `PaymentService.Charge(order_id, amount, idempotency_key=order_id)` — local transaction: `payments` row (`PENDING → AUTHORIZED`), then a capture. Compensation: `Refund` (or `Void` if not yet captured).
4. On success: `OrderService` marks the order `CONFIRMED` and emits `OrderConfirmed`; inventory turns the reservation into an allocation.
5. On any failure: run the compensations in reverse. The order ends `CANCELLED` with a reason.

**The saga is state, not a function.** Persist `saga_state` (`step`, `status`, `attempts`, `next_retry_at`) in a table — a worker resumes it after a crash. A saga that only lives in a process dies with the process.

**Choreography alternative:** services subscribe to each other's events (`OrderCreated` → inventory reserves → `InventoryReserved` → payment charges). Simpler to start, harder to see the whole flow; use it when the steps are few and the team boundaries are stable.

## 3. The hard parts the interviewer is looking for
- **No blind retries on money.** If `Charge` times out, you don't know if it succeeded. The orchestrator *queries* `PaymentService.GetCharge(order_id)` before deciding to retry or compensate. Idempotency key = `order_id`, so a retry is safe anyway.
- **Idempotency on both sides.** Every command carries an idempotency key; the service stores it with the result and returns the stored result on a repeat. Two-phase: "already applied, here is the outcome".
- **The transactional outbox.** Writing to your DB and publishing to Kafka are two writes. Write the event to an `outbox` table in the same transaction as the state change; a relay publishes it and marks it sent. Without this, a crash between the two loses an event or publishes one for a rolled-back write.
- **The user is not blocked.** Respond as soon as the order is `PENDING` (`202`-style); the client polls or subscribes to status. The slow path (payment provider, fraud check) runs behind the saga.
- **Reservations expire.** A TTL on the inventory reservation means an abandoned saga releases stock by itself — and the release job is idempotent (release an already-released reservation is a no-op).
- **Semantic lock / pending state.** Inventory shows `available = on_hand − reserved`; a second user cannot buy the last unit while the first saga is in flight.
- **Partial compensations fail too.** A refund can fail. Retry with backoff, then move the saga to `NEEDS_ATTENTION` with a dead-letter queue and an operator screen — never silently drop a compensatable failure.
- **Ordering.** Events for one order must be processed in order (`order_id` as partition key), or consumers must be idempotent and tolerant of reordering via a version number.
- **Visibility for support.** A `saga_events` table (`saga_id`, `step`, `status`, `payload`, `created_at`) is the single thing support reads when a customer says "my order is stuck".

## 4. What you say about 2PC
Two-phase commit needs a coordinator, locks rows across services for the length of the transaction, and blocks if the coordinator dies. It is fine inside one database or between two tightly coupled services with low traffic; it is the wrong default for three services under load. Say that, then say "so we use a saga with compensations", and you have the trade-off on the table.

## 5. Failure modes worth naming
- Payment provider slow → saga waits, order stays `PENDING`, client shows "confirming…".
- Duplicate click → same `idempotency_key` → same saga, one charge.
- Inventory reserved, payment declined → release reservation, cancel order, no charge left behind.
- Refund fails → retry; after N attempts → `NEEDS_ATTENTION` + alert.
- Orchestrator crashes → new worker picks the saga up from `saga_state`.

## 6. The 60-second version
"Order created PENDING with an idempotency key. An orchestrated saga reserves inventory with a TTL, charges payment with the order id as the idempotency key, then confirms. Every step writes to an outbox in the same transaction as its state change; a relay publishes. On failure, run compensations in reverse: refund, release reservation, cancel order. A timed-out charge is queried, not retried blindly. Saga state is persisted so a crash resumes. Two-phase commit is the alternative and it is the wrong default across three services."
