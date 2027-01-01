# Design a hotel booking system: the system design interview breakdown

**The prompt:** "Design a system like Booking.com where people search hotels, hold a room while they pay, and never get double-booked."

The trap is treating this as "a listings table and a bookings table". The interviewer wants the thing that actually breaks: two users, one last room, and a payment that takes 40 seconds.

## 1. Clarify in one breath
- Two different problems: **search/read** (huge, cacheable) vs **booking/write** (small, must be strictly correct).
- Overbooking allowed? No for the hotel's own inventory; yes (then compensated) is a valid business answer — say which.
- Volume: 2M searches/day, 50k bookings/day, 30:1 read:write at least.
- Consistency: a room must never be sold twice. Search results may be a few seconds stale.

## 2. Read path (search)
1. Hotels, rooms, rates live in a relational store as the source of truth.
2. A denormalised **search index** is built from it (Elasticsearch/OpenSearch, or a denormalised table): one document per hotel with geo point, price, rating, amenities, and a coarse "available on date D" flag.
3. Availability is **not** kept perfectly in the index. Search returns candidate hotels; the real availability check happens at booking time. Say this explicitly — it is the difference between a senior and a mid-level answer.
4. Cache popular destination+date searches for 5–10 minutes. Prices are per-room-type per-date rows, so a rate cache keyed by `(hotel_id, date, room_type)` is cheap and safe.

## 3. Write path (booking) — the core of the answer
1. User picks a room type and dates → the API creates a **reservation hold** with a TTL (10–15 minutes) before payment starts.
2. The hold is a conditional update against inventory:
   `UPDATE room_inventory SET held = held + 1 WHERE room_type_id = ? AND date = ? AND sold + held < total`.
   Do it per night of the stay, in one transaction, in sorted `(room_type_id, date)` order to avoid deadlocks.
3. If any night is full, the transaction rolls back and the user sees "sold out on the 14th" — specific, not "error".
4. Payment is taken while the hold is live. On success: hold → sold. On timeout/failure: hold released by a TTL sweeper.
5. **Idempotency key** on the booking endpoint (client-generated) so a double-click or a retry never creates two reservations.

## 4. Scale and the parts people forget
- **Hot rooms:** a single date for a popular hotel is a contention point. Shard inventory by `(room_type_id, date)` rows (already the natural key), or hold `total` slots as N token rows and decrement one. Both are fine; naming the contention is what counts.
- **The 10-minute hold is a queue of death:** if 100k people hold rooms for 15 minutes, inventory looks sold when it isn't. Cap holds per user, and shorten TTL at peak.
- **Sweeper** runs every 30s: find holds past `expires_at` and release. Make it idempotent (release only rows still in `held` state).
- **The hotel's own system (PMS) is a second writer.** Real world: hotels sell on their own too. Sync via a channel manager with a reconciliation job; accept that a rare overbooking is resolved by walking the guest to another room, and show the compensation path.

## 5. Follow-ups you should expect
- *"How do you search by date without scanning everything?"* Availability index per hotel per date (bitmap or a small row per date), plus the standard geo + price filters; filter by date first because it is the most selective.
- *"User's payment succeeds after the hold expired."* Two options: try to re-acquire the hold and refund if it fails, or honour it and find inventory elsewhere. Pick honour-if-possible and state the refund path.
- *"How do you stop a bot from holding every room?"* Per-account and per-IP hold limits, plus a captcha on the hold endpoint.
- *"Consistency across regions?"* Bookings go to one home region per hotel; reads can be local and stale.

The answer that lands separates search (stale is fine) from inventory (never wrong), and puts a TTL hold between them.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=hotel-booking)*
