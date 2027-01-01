# Design refunds: the system design interview breakdown

**The prompt:** "A customer asks for their money back. Sometimes it is a full order, sometimes one item, sometimes after a partial capture. Design the refund flow so money moves once and the ledger always adds up."

The interview is about **money that can only move forward**, **idempotency across a flaky payment provider**, and **the difference between an intent and a settlement**.

## 1. Clarify in one breath
- Input: a refund request — `order_id`, items (or amount), reason (return, goodwill, chargeback, duplicate).
- Rules: refund at most what was captured, minus what has already been refunded; taxes, discounts and the shipping fee apportioned per item; returns may arrive after the refund is issued (goodwill) or before (return-first).
- Output: one or more provider refunds, a ledger entry per refund, and a status (`pending`, `succeeded`, `failed`, `reversed`) the UI can show.
- Constraints: the provider can time out after it has already refunded money. Retrying naively refunds twice.

## 2. The shape: a refund is its own record
- `refunds(id, order_id, amount_cents, reason, state, idempotency_key, created_at)` plus `refund_items(refund_id, order_line_id, qty, amount_cents)`.
- **Never mutate the order's paid amount.** The order is the history; the refunds are the adjustment. Available-to-refund = captured − sum(refunds not in `failed`), computed on the server with a row lock on the order (`SELECT ... FOR UPDATE` or an optimistic `version`).
- **Reserve before calling the provider**: insert the refund row in `pending` with a unique idempotency key (`order_id:refund_id`), so a concurrent second click sees the reserved amount and cannot exceed the capture.

## 3. Idempotency is the whole design
- The idempotency key is generated **once**, stored on the refund row, and reused on every retry.
- Provider call: `POST /refunds {payment_id, amount, idempotency_key}`. On timeout, do **not** create a new key and retry — the same key, and if the provider returns "already exists", look it up and adopt its result (`GET /refunds?payment_id=...`).
- **A state machine, not statuses assigned ad hoc**: `pending -> succeeded | failed`, `succeeded -> reversed`. Each transition is a conditional update on the current state so a late webhook cannot overwrite a final state.
- **Webhooks are the source of truth for settlement**; the API response is only an acknowledgement. Handle `refund.succeeded`, `refund.failed`, and reconcile a `pending` refund older than a few minutes with a poll.

## 4. Partial refunds add up
- Refund per line: `amount = captured_line_amount - already_refunded_line_amount`. If the order had a 10% discount, the line's captured amount is the discounted one — store what was captured per line at capture time rather than recomputing it.
- **Rounding**: tax and discount splits round per line, and the remainder is assigned to the last line so the sum of refunds equals the capture to the cent. Money in integers.
- **Shipping**: refund only when all lines are refunded or when the policy says so; a flag on the refund, not an afterthought.
- **Over-refund guard**: a database constraint or the locked check above; a unique index on `(order_id, idempotency_key)`.

## 5. Failure and edge cases
- **Provider down**: the refund stays `pending` and is retried by a worker with backoff; the customer sees "refund on its way", not an error. Do not fail the user's request for the provider's problem.
- **Insufficient provider balance / card closed**: the provider refuses — mark `failed`, tell the customer the money could not be returned to that card, and move to a manual payout path.
- **Chargeback after refund**: the chargeback case stores the provider dispute id; a refund already issued means the dispute is "won" only if the refund predates it.
- **Partial capture (e.g., one item out of stock)**: available to refund is the captured amount, not the order total.
- **Multi-currency**: refund in the currency of the capture only; do not convert.

## 6. The ledger
- Every state change writes an append-only entry: `(entry_id, order_id, refund_id, direction, amount_cents, currency, reason, created_at)`.
- The ledger is the audit trail and the reconciliation source; the order summary is derived by summing it.
- **Reconciliation job** daily: for every `pending` refund older than X, query the provider; every `succeeded` refund must have a provider id; totals per currency must equal captured − refunded.

## 7. Follow-ups to be ready for
- *"How do you handle a customer refunded twice because of a retried request?"* — Idempotency key on the provider call and a unique index locally; a duplicate request sees the existing row and returns it.
- *"Refund to store credit instead of the card?"* — Same refund row with `method`; credit is a synchronous ledger entry, the card is an async provider call. Same state machine, different executor.
- *"How does the customer see it?"* — The refund's state machine maps to UI states; expose the provider timeline by querying it when the status is `pending` past its SLA.
- *"How do you test it?"* — Provider sandbox with injected timeouts: assert one provider call with one key across all retries, and a reconciliation test where the webhook arrives before the API response.
