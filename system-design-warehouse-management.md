# Design a warehouse management system: the system design interview breakdown

**The prompt:** "A retailer with five distribution centres wants a system to track inventory movements, direct pickers and packers, and keep stock counts accurate. Design it."

The interview is about **inventory accuracy with concurrent physical events**, **work assignment to people on the floor**, and **an up-to-the-second view of what exists where**.

## 1. Clarify in one breath
- Locations: warehouses, zones, aisles, bins. Items: SKUs with lots/serial numbers and expiry for some. Units: cases and eaches with conversion.
- Events: receiving, putaway, replenishment, picking, packing, shipping, cycle counts, transfers, returns.
- Goals: accurate counts, fast fulfilment, and a documented movement history per unit.

## 2. Inventory as an append-only movement ledger
- Every physical change is a movement `(id, sku, lot, qty, from_location, to_location, reason, user, device, at)`; current stock per location is a materialised balance updated in the same transaction or projected from the ledger.
- Balance updates are conditional: `UPDATE balance SET qty = qty - n WHERE location = ? AND qty >= n`; zero rows means insufficient stock and the operation fails loudly.
- Idempotency: every scan task carries a client-generated id; a duplicate scan message (flaky handheld) does not double-count. Serial numbers prevent the same unit being moved twice.
- Ledger is the source of truth for audits; balances are derived and can be rebuilt.

## 3. Directing the work
- Work comes from waves: orders grouped into waves by zone, carrier cut-off and priority. The system breaks a wave into pick tasks assigned to workers with load balancing by zone.
- A worker's device shows one next task at a time; the server assigns on device poll (long-poll or websocket), so a disconnected device just reconnects and asks for the next task.
- Reassignment is cheap by design: tasks have a lease; if a worker goes idle or logs off, the lease expires and the task returns to the pool. Completed scans are idempotent, so a reassigned task never double-picks.
- Exceptions (item missing, damaged, bin mismatch) are first-class outcomes with a short reason list, creating a count task or a cross-dock move instead of blocking the worker.

## 4. Counts and accuracy
- Cycle counts scheduled by ABC velocity, after exceptions, and on a random sample; a count is an adjustment movement with a reason and requires a second scan above a threshold.
- Discrepancies between expected and found shrink the trust in the balance; track accuracy per zone and per process so a recurring bin error is visible.

## 5. Replenishment and receiving
- Replenishment triggers when pick-face balance drops below a threshold minus open picks; it is a move task, so pickers don't stop.
- Receiving is a checksum against the ASN: over/under/damaged receipt creates its own records; putaway suggests bin locations by size and velocity, with the final scan confirming the bin.

## 6. Scale and offline behaviour
- Per warehouse, the write volume is moderate, but bursts come at wave releases and at network outages. Handhelds buffer scans locally with timestamps and sync later; the ledger accepts out-of-order events with idempotency keys and re-derives balances.
- Warehouse-level partitioning keeps sites independent; cross-warehouse transfers are two shipments with in-transit inventory so stock is never both in two places.

## 7. Trade-offs to name
- **Ledger vs mutable balances only:** ledger is auditable and rebuildable at the cost of storage; balances are a cached projection.
- **Warehouse-directed vs worker-chosen work:** directed work is faster and fairer; allow worker choice in low-volume zones.
- **Real-time central view vs local-first:** local processing keeps the floor running through outages; central view reconciles on sync.

## What the interviewer listens for
- Movement ledger as truth, conditional updates on balances, idempotent scans.
- Lease-based task assignment with safe reassignment.
- Exceptions as normal outcomes creating follow-up tasks.
- Offline buffering and reconciliation for an unreliable warehouse network.

**Two pickers scan the same last unit within the same second. Both devices show it picked. What does the server do, and what does each picker see?**
