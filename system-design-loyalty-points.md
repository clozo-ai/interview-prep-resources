# Design a loyalty points program: the system design interview breakdown

**The prompt:** "Customers earn points on orders, redeem them for discounts, and points expire. Show the balance, the history, and the value the customer sees. Design it so the balance is always explainable."

The interview is about **a points ledger with expiry lots**, **redemption that must be atomic with checkout**, and **the accounting of points you owe**.

## 1. Clarify in one breath
- Earn: N points per dollar on paid orders (and bonus events), sometimes pending until the refund window closes.
- Redeem: convert points to a discount at checkout, sometimes partially.
- Expire: points from each earn expire after 12 months; older points are spent first.
- Display: balance and a statement of earn/spend/expire per transaction.
- Constraints: high write rate during sales, redemptions racing, points should never be lost or double-counted.

## 2. Points are lots, not one number
- A single `balance` column breaks the moment points expire at different times. Store **lots**: `point_lots(id, member_id, earned_at, expires_at, points, remaining, source_type, source_id, state)` and **redemptions**: `point_ledger(id, member_id, lot_id, delta, ref_type, ref_id, created_at)`.
- Balance = `SUM(remaining)` over lots; available = those with `expires_at > now()` and `state='active'`.
- **FIFO spending**: redeem from the oldest-expiring active lots first. That is the rule customers complain about when it is "magic" — so show it in the statement: "used 200 pts (expiring Jun 30) + 150 pts (expiring Aug 12)".
- Pending earn: a lot with `state='pending'` and a release date (`expires_at` does not start until release). Refunds cancel the pending lot instead of clawing back from an active balance — the same reason you wait for the refund window.

## 3. Redemption at checkout: reserve, then commit
- At checkout the app asks to spend K points. That is a **reservation**: pick the lots FIFO, decrement `remaining` in a single transaction with row locks (or conditional `UPDATE ... WHERE remaining >= x` per lot, ordered by id to avoid deadlocks), write ledger entries with `state='pending'` tied to the checkout id.
- On successful payment, pending → posted. On failure or 15-minute timeout, release back to the lots (increment `remaining`, write reverse entries). The hold TTL sweeper is what keeps abandoned checkouts from eating points.
- **Idempotency**: ledger entries unique on `(ref_type, ref_id, kind)`; a retried checkout cannot spend the same checkout id twice.
- Discount value: `points × conversion_rate` per program config version; store the rate used on the ledger entry so old statements stay correct when the rate changes.

## 4. Expiry is a scheduled job, not a read-time filter
- Every night, sweep lots with `expires_at < now()` and `remaining > 0`: write an expiry ledger entry, zero the lot, state `expired`. The customer also gets an email "your 300 points expire in 7 days" — which is also a nice re-engagement loop.
- The available balance query can still filter on `expires_at > now()` so a missed sweep never shows spendable expired points. Belt and braces.
- **Never delete expired lots**; liability and audit want them.

## 5. Liability and the business view
- Points are a liability in currency: `outstanding_points × conversion_rate`. Report a daily rollup per program (issued, redeemed, expired, outstanding) — not a live full-table sum.
- Breakage assumptions change accounting; the rollup is what finance consumes. Say it is a `SELECT ... GROUP BY` over the daily ledger rollups, not the raw ledger.
- Program configuration (earn rate, bonus events, expiry months, max redeem %) is a versioned config, not constants in the code. Changing earn rate affects future lots only.

## 6. Failure and edge cases
- **Two tabs checkout with all points**: the conditional update lets one through; the second sees a lower balance and the UI recalculates the discount.
- **Refund after points were spent**: refund the cash and re-credit points as a new lot (or cancel pending earn) — write the policy, don't improvise.
- **Bonus points for a promotion** (double points weekend): promo lots with their own expiry and source; cap per member per period in the config.
- **Account merge** (duplicate accounts): move lots to the surviving member, keeping `expires_at` intact; never reset expiry on a merge (that is a loophole).
- **Clock/timezone**: expiry evaluated at the program's business timezone; store instants in UTC and test the edge on 1 Jan.
- **Rate mismatch in historical statements**: read the rate stored on the entry; never recompute from today's config.

## 7. What separates a strong answer
Lots with expiry and FIFO spending instead of a single balance, pending vs active earn tied to the refund window, reserve-and-commit redemption with idempotent ledger entries, expiry as a sweep with a read-time filter as backup, and a liability rollup with versioned config. Mentioning the "points expire in 7 days" email shows you think of the program as a product, not just a table.
