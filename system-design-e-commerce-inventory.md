# Design inventory for an e-commerce catalog: the system design interview breakdown

**The prompt:** "Design the system that tracks how many of each product a store has, across warehouses."

Different from a flash sale: here the question is **many SKUs, many warehouses, and a true count that every system agrees on** — plus how a change in one warehouse shows up on a product page.

## 1. Clarify in one breath
- 10M SKUs, 50 warehouses, inventory updated by receiving, orders, returns, and cycle counts.
- A product page shows "in stock / low stock / out of stock" that is **allowed to be seconds stale**; a checkout that commits to a unit is **not allowed to be wrong**.
- Reads outnumber writes 100:1 — every product view reads availability.
- Audit is a requirement: "where did these 12 units go?" must be answerable.

## 2. Two truths: the ledger and the view
- **The ledger is the truth:** an append-only list of movements per `(sku, warehouse)` — `received +50`, `sold -1`, `returned +1`, `damaged -2`, each with an idempotency key and a timestamp. The current count is the sum of the ledger.
- **The view is a cache:** a materialized `availability(sku)` row or cache key computed from the ledger, refreshed on each movement (or by a stream). Product pages read the view, never the ledger.
- Never `UPDATE stock SET n = n - 1` as the only record. That is how a count drifts and nobody can explain the number.

## 3. The reserve-commit pattern
- Checkout does not take the unit directly. It **reserves**: `POST /reserve {sku, qty, order_id}` → the inventory service atomically checks available ≥ qty and writes a reservation with TTL (15 min).
- Payment success → `commit` reservation (ledger entry `sold`), payment failure or timeout → `release` (reservation expires, availability returns).
- Every call carries the `order_id` as the **idempotency key**, so a retried call does not double-reserve or double-commit. Reserve/commit/release are a small state machine: `reserved → committed | released`.

## 4. Keeping SKUs independent
- Shard the ledger by `sku` (hash), so different products never contend. All movements for one SKU go through the shard that owns it → the sum is always consistent.
- Availability cache per SKU with an atomic decrement for the reserve path (Redis Lua: check ≥ qty, then decrement and write the reservation together).
- Multi-warehouse: availability per `(sku, warehouse)`; the product-page view is the **aggregate** across warehouses, updated by a stream consumer from each warehouse's movements. A stale aggregate is fine for browsing; reserve picks the warehouse at commit (nearest with stock).

## 5. The edge cases interviewers probe
- **Undersell vs oversell:** for browse, stale is fine. For reserve, the atomic check is the gate. If the cache and the ledger disagree, the ledger wins and the reserve call re-reads the ledger row.
- **A warehouse goes offline:** its movements queue locally; when it reconnects they replay in order, idempotent by movement id. The aggregate view just lags.
- **Cycle count finds a shortage:** that is a ledger entry (`adjustment -3`) with a reason code, not a silent overwrite. The ledger explains every unit.
- **Returns restock:** `returned +1` only after inspection — a separate state, so the item isn't sellable while in transit.
- **Concurrency on the last unit:** the reserve is a single atomic operation on the SKU's shard, so two buyers cannot both see "1 available" and both succeed.

## 6. Follow-ups you should expect
- *"How do you answer 'where did these 12 units go'?"* Replay the ledger for `(sku, warehouse)` for the period — movements, reservations, and adjustments with who/what/when.
- *"How big does the ledger get?"* Append-only, partitioned by month and shard; the view stores the current count so reads never touch the ledger; snapshots (checkpoints) every N entries keep replay bounded.
- *"How do you show stock on the page without hammering the DB?"* CDN + per-SKU cache of the aggregate, 30–60s TTL, invalidated on a movement event if the SKU is in the hot set.
- *"How do you handle a SKU in 50 warehouses?"* Aggregate per SKU for display, per warehouse for reserve; the reserve picks a warehouse with stock and falls back to another if the first fails.
- *"Why not a single DB with transactions?"* You can, at small scale — say it, then explain where the hot SKU and 50 warehouses push you to a ledger + cache + reservation model.

The answer that lands: append-only ledger per SKU as truth, a cached availability view for reads, reserve/commit with idempotency keys and TTLs for writes, and shard by SKU so the last unit is still decided by one atomic operation.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=inventory)*
