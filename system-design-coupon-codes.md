# Design a coupon code system: the system design interview breakdown

**The prompt:** "Design a coupon system for an e-commerce site. A code can be single-use, limited to the first 10,000 users, or valid only for a category. It must never be redeemed more than allowed, even under a flash sale."

The shape is **a counter that must not go negative plus a redemption record that must not duplicate**. The interview is about where you put the atomic check.

## 1. Clarify in one breath
- Code types: percentage or fixed discount, one per user, one global (first N), category-restricted, expiry window, stacking rules.
- Correctness rules: usage count never exceeds the cap; a user can use a one-per-user code once; the discount applied is the one that was valid at checkout start.
- Scale: 50M redemptions/day normally, 100x in the first minute of a flash sale.
- Money is involved, so a wrong discount is a refund and a support ticket.

## 2. Code definition is config, redemption is a record
- The **coupon definition** (code, type, cap, per-user limit, validity window, category) is read-mostly config, cached in memory on the checkout service and refreshed on a version bump.
- The **redemption** is a row keyed by `(code, user_id)` - that unique key is what enforces "once per user" and gives you the audit trail.

## 3. The counter: atomic decrement where the data lives
- For a capped code, keep the remaining count in one place and decrement with a single atomic operation: a SQL `UPDATE coupons SET used = used + 1 WHERE code = ? AND used < cap` returning affected rows, or a Redis `DECR` on a key that was initialised to the cap.
- The affected-rows check is the whole answer: if it returns 0, the code is exhausted; if 1, this request owns a slot. Do not read-then-write - two requests read 9,998 and both write 9,999.
- If the remaining count is hot (a flash-sale code with 100k requests/second), shard the counter into N buckets (cap/N each) and pick a bucket by hash of user id; the sum is approximate only in the sense that some buckets empty before others - cap still never exceeded.

## 4. Do not hold the slot through the payment
- Checkout has two steps: validate+reserve, then pay. Reserve writes the redemption row in `reserved` state with an expiry (e.g., 15 minutes) and decrements the counter; payment success flips it to `confirmed`; expiry or failure releases the slot (counter +1, row deleted or marked `expired`).
- Release must be idempotent: a release retried twice must not add 2 back. Key it on the reservation id and check the transition.
- The alternative - decrement only on payment success - needs the order to be created with the discount already locked, so you still need the reservation. Say why you cannot decrement at the end.

## 5. One transaction boundary for the money part
- The redemption row insert and the counter decrement happen in the same database transaction (or with an outbox event if the counter is in Redis, replayed idempotently). If one succeeds and the other does not, you either lose a slot or oversell one.
- Redis counter + DB row: write the DB row first in `reserved`, then `DECR` Redis; if the DECR says exhausted, roll the row back to `rejected`. The DB is the source of truth on recovery; Redis is rebuilt from the confirmed count after a restart.

## 6. Follow-ups you should expect
- *"A user retries checkout on two devices at once."* The unique `(code, user_id)` key lets one insert win; the second gets a duplicate-key error and is told "already applied". The reservation expiry means a stale attempt cannot block the user forever.
- *"The counter says 0 but a payment fails."* Reservations expire; a sweeper releases unpaid reservations after 15 minutes and the count goes back up.
- *"How do you apply the best of two codes?"* Evaluate rules at reserve time, deterministic ordering (stackable flag, priority), and store the applied combination on the order - never recompute at payment time, config may have changed.
- *"Can you withdraw a leaked code?"* A pause flag on the definition (campaign status `paused`) checked in the cached config; in-flight reservations are honoured, new ones rejected.
- *"How do you test it?"* A concurrent test with 2x the cap on one code, asserting `used <= cap` and every confirmed redemption unique. That test is the answer to the race question.

## 7. What good sounds like
"The code definition is cached config. Redemption is a `(code, user_id)` row plus an atomic conditional decrement - `used < cap` in the same statement, or a sharded Redis counter with the DB row as the ledger. Checkout reserves a slot with a 15-minute expiry, confirms on payment, and a sweeper releases expired reservations idempotently. Reads may be approximate, but the cap is never exceeded because the check and the increment are one operation."
