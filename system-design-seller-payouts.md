# Design seller payouts: the system design interview breakdown

**The prompt:** "A marketplace takes orders all month, keeps its commission, and pays each seller the balance. Sellers see what they earned, when it will arrive, and why a number changed. Design it."

The interview is about **a ledger that must add up to the cent**, **a payout run that is exactly-once from the seller's point of view**, and **the money you are not allowed to pay yet** (refunds, chargebacks, holds).

## 1. Clarify in one breath
- Every order produces money owed to a seller: item price + shipping − commission − fees.
- Not all of it is payable now: refunds, chargebacks, and a rolling reserve can take it back.
- Payout = a transfer to the seller's bank on a schedule (weekly, or on-demand) or threshold.
- Seller sees a statement: line items in, withdrawals out, running balance.
- Constraints: thousands of sellers, different banks, the processor can fail mid-batch, and a seller must never be paid twice.

## 2. The ledger is double-entry and append-only
- Never store "seller balance = 123.45" and mutate it. Post entries: `ledger_entries(id, account, amount_cents, currency, ref_type, ref_id, created_at)` where every transaction sums to zero (debit seller payable, credit platform revenue, credit payment clearing).
- Balances are `SUM(amount)` per account, cheap because accounts are small and you snapshot per period.
- **Line items are immutable.** A refund does not edit the order's entry; it posts a new, opposite entry that references the original. That is what lets the statement explain itself: "Order #9182 +$40.00, Refund for #9182 −$40.00, Payout −$118.40".

## 3. What is payable now: the available balance
- `available = sum(posted entries) − sum(entries in reserve) − sum(pending payout holds)`.
- **Pending vs posted** matters: an order that has shipped and is past the refund window posts to available; a fresh order posts to `pending` until the window passes, so a refund two days later never has to claw back from a bank transfer.
- **Chargebacks** arrive late (up to 90 days). The reserve is the answer: hold a percentage or a fixed number of days of sales in `reserve`, release it on schedule. Say it as a business rule with a config, not a magic number.
- **Seller-level negatives**: a refunded order whose payout already went out makes the balance negative. Do not "correct" the bank; carry the negative forward and offset the next payout, and only debit the bank account if the seller leaves with a debt (policy decision).

## 4. The payout run: reserve first, then transfer
- On schedule: select eligible sellers (`available >= threshold`, `payout_enabled`, no KYC hold), and for each insert a `payouts(id, seller_id, amount_cents, state='pending', idempotency_key)` row plus a ledger hold that subtracts from available. **The reserve happens in one serializable transaction per seller** (row lock on the balance/snapshot), so a concurrent on-demand payout cannot spend the same money.
- Then call the processor (Stripe Connect transfer / bank API) with the payout id as the **idempotency key**. Success → `paid` with provider id; timeout → keep `pending`, do NOT create a second transfer; a reconciliation worker queries the processor by key and adopts the outcome.
- States: `pending → paid | failed`; `failed` releases the hold back into available and notifies the seller. Every transition is a conditional update.
- **Batching**: thousands of transfers go in a queue, not one request. Per-seller failure does not block the run.

## 5. Statement and notifications
- `GET /sellers/{id}/balance` returns available, pending, reserve, and next payout date, computed from the ledger (or cached snapshots per day).
- `GET /sellers/{id}/statement?month=` is the ledger filtered by account and date, paginated by keyset on `(created_at, id)`, with export as a background CSV.
- Email on payout paid/failed with amount and reference; a failed payout shows the reason the processor gave, verbatim where possible.

## 6. Failure and edge cases
- **Duplicate payout on worker retry**: idempotency key is the payout id; the processor dedupes and the local unique index on (seller, period) blocks a second row for the same run.
- **Processor timeout**: payout is `pending` forever until reconciliation; sellers see "processing", not "failed".
- **Currency and rounding**: store amounts in integer minor units per currency; commission computed per line and rounded half-even, remainder to the platform; never float.
- **Seller changes bank mid-run**: the transfer carries the bank ref at time of creation; a change applies to the next run.
- **Refund after payout**: negative carry-forward; if the seller has no future sales, dunning or offset.
- **Backfill / reprocessing a day**: ledger entries are idempotent on `(ref_type, ref_id, account, kind)`, so replaying an event does not double-post.

## 7. What separates a strong answer
Double-entry ledger with immutable entries and a statement that explains itself, pending vs available vs reserve so refunds never claw back from a bank, payout reservation under a lock with the payout id as the idempotency key, and reconciliation instead of blind retries. Calling out that chargebacks arrive months late — and that the reserve is a policy, not a formula — is the part that sounds like someone who has run payouts.
