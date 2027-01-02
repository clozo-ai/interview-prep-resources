# Design a concert seat map and ticket allocation system: the system design interview breakdown

**The prompt:** "Design the seat-selection step of a ticketing site: a venue map with 20,000 seats, buyers pick seats and pay, and two buyers never get the same seat."

The interview is about a **huge, contended, grid-shaped inventory**, **displaying a live map cheaply**, and **locking the right amount for the right time**.

## 1. Clarify in one breath
- Actors: buyer, event, venue (sections, rows, seats), payment provider.
- Objects: `event`, `seat`, `seat_status`, `hold`, `order`.
- Targets: the map loads in under a second, a seat is held the moment it is selected, abandoned carts release seats in minutes, one seat can never be sold twice.

## 2. State per seat, not per order
- Inventory is one row per seat per event: `(event_id, seat_id, status, hold_id, version)`. For 20,000 seats and a few thousand events that is tens of millions of narrow rows — fine in a relational database with a primary key on `(event_id, seat_id)`.
- Selling is a **conditional update**: `UPDATE seat SET status='sold' WHERE event_id=? AND seat_id IN (...) AND status='held' AND hold_id=?`. Affected rows must equal the number of seats or the transaction rolls back. This single statement is the whole concurrency story; everything else is about holding and display.
- Seats of a buy-group (a "block" of 4 adjacent) are held in one transaction sorted by seat id so two buyers cannot deadlock or split a group.

## 3. Holds with a clock
- Selecting seats creates a hold with `expires_at = now + 8 minutes` (configurable), mapping `hold_id -> seat ids`. The hold is the only thing that can turn a seat to `sold`.
- Expiry is lazy-first: status `held` with an expired `expires_at` is offered again on the next attempt (treat as free); a sweeper also clears expired holds every few seconds so map snapshots are truthful. Payment confirmation arrives before expiry in the happy path; a late confirmation after expiry is accepted only if the seat is still `held`/expired and not taken, otherwise the buyer is refunded with a clear message.

## 4. Serving the live map
- Nobody sends 20,000 seat objects per request. The map is served as a **compressed status bitmap per section** (one bit sold, one bit held, or a 2-bit status), versioned by an incrementing `map_version` per event. Clients fetch the full bitmap once, then poll or subscribe to a delta endpoint (`?since=version`) returning changed seat ids.
- Snapshots are cached in Redis/CDN per event with short TTL; writes update the cache after commit via outbox, and the version number prevents stale overwrites. Map reads may be slightly stale; the hold attempt is authoritative — say that explicitly.
- Per-section allocation tables (sharding by section) let hot events scale across databases while a single section's transaction stays local to one shard.

## 5. Fairness under a rush
A million people hitting "buy" at on-sale time is a queue problem before it is a database problem: a **virtual waiting room** admits buyers in batches with a signed token, a per-event token bucket limits entry to protect the seat database, and bots are throttled by per-account purchase limits and device fingerprint rates. The waiting room is the answer to "traffic spikes", and the seat condition is the answer to "no double sale".

## 6. Payments and release
- The payment attempt carries the `hold_id`; success writes the order and marks seats sold in one transaction; failure releases the hold immediately. Idempotency keys make retried payment callbacks safe.
- Orders are immutable; refunds and resales are new rows referencing the original seat allocation.

**Trade-offs to name:** relational seat rows (strong constraints, hot rows) vs Redis atomic counters / Lua scripts (very fast, durability concerns) vs per-section shards (scales, cross-section group buys get complex); bitmap map (compact, cheap) vs WebSocket delta of every seat (live, heavier server state).

## 7. Follow-up that separates candidates
"A buyer holds 8 seats and their card is declined twice." Answer: the hold stays owned by that buyer until `expires_at` (retries use the same hold), the seats are not released to others while the retry window is open, and the sweeper frees them at expiry — no partial sale, no duplicate sale.

Full breakdown in the repo: `system-design-seat-allocation.md`.
