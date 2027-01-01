# Design a flash sale: the system design interview breakdown

**The prompt:** "An e-commerce site runs a sale at midnight: 10,000 items of one product, 1M users hitting 'buy' at the same second. Design it."

This is the classic **overselling** question. The interviewer wants to hear inventory correctness under extreme concurrency, not a CRUD order table.

## 1. Clarify in one breath
- One SKU, 10,000 units, 1M concurrent buyers in the first 10 seconds.
- **Never sell more than you have** — overselling costs refunds and angry customers. Underselling (a unit left unsold) is acceptable.
- A user who gets a unit must hold a reservation while they pay, say 10 minutes, then the reservation expires.
- Reads (browsing) are 100x writes (buying) during the Sale.

## 2. The core: decrement atomically, in one place
- Keep the hot SKU's stock **in memory on one owner** (or a sharded counter with the SKU pinned to one shard). Purchase = a single atomic decrement: Redis `DECRBY`/Lua script, or a DB `UPDATE stock SET n = n - 1 WHERE sku = ? AND n > 0`.
- Check-and-decrement must be **one atomic step**: "read 1, then write 0" from two threads is how you oversell 10,001.
- If the atomic decrement says 0, the user is told "sold out" immediately — no queue, no waiting.

## 3. Reservations, not orders
- On a successful decrement, create a **reservation** with a TTL (10 min) and the user id. Payment turns the reservation into an order; expiry returns the unit with an atomic increment.
- Payment must be **idempotent** on a reservation id so a double-click or a retried webhook does not charge twice or consume two units.
- A background sweeper releases expired reservations; the sweeper is idempotent too (compare-and-set state: `held → expired`).

## 4. Surviving the thundering herd
- **Rate-limit per user** at the edge (one buy request in flight per user, token bucket) — most of the 1M are double taps and refreshes.
- **Virtual waiting room / queue** in front: a token lets the first N users through per second. This converts a spike into a steady stream the stock service can handle.
- **Cache the product page** and stock count at the CDN with a 1s TTL; the "buy" button is the only thing that hits the stock service.
- Deduplicate by `(user_id, sale_id)`: a unique key on the reservation table means a retry returns the existing reservation instead of taking a second unit.

## 5. Data and consistency
- The stock service is the **source of truth**; the DB row is reconciled asynchronously (stock = initial − reservations). If the cache restarts, rebuild from DB plus live reservations.
- The order DB is write-heavy but not the bottleneck once the stock decision was made in one atomic place.
- **Exactly-once on the client:** the response to "buy" is the reservation id; if the client times out, it queries by `(user_id, sale_id)` rather than retrying blind.

## 6. Follow-ups you should expect
- *"How do you shard one hot SKU across 10 servers?"* Split stock into 10 buckets of 1,000, each shard decrements its own; a shard that hits 0 asks a neighbour to lend stock. Simpler: a queue hands out 1,000-unit lots to shards.
- *"What if the stock service crashes after the decrement but before the response?"* The reservation is written as part of the same atomic operation (Lua script: decrement + write reservation), so either both happen or neither.
- *"How do you prevent one bot from buying everything?"* Per-user rate limit, a cap per account, and a CAPTCHA at the queue entrance.
- *"How do you test it?"* A load test of 10k virtual users against a single decrement, asserting final count is exactly 0 and never negative.
- *"How do you tell the graph it's over?"* The counter reaching 0 is the event; broadcast "sold out" to the CDN so the page flips without every user hitting the stock service.

The answer that lands: one atomic decrement per SKU, reservations with TTLs instead of direct orders, idempotency on every write, a queue to flatten the spike, and reconcile the truth from the DB.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=flash-sale)*
