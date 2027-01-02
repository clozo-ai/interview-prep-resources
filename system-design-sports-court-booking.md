# Design a sports court booking system: the system design interview breakdown

**The prompt:** "Design a system where people book sports courts (tennis, padel, badminton) by the hour at venues near them. Two people must never get the same court and slot."

The interview is about **grid-shaped inventory (court x time slot)**, **two-sided contention between casual players and venue owners**, and **time zones and cancellation rules**.

## 1. Clarify in one breath
- Actors: player, venue owner, staff at the desk, payments provider.
- Objects: `venue`, `court`, `opening_hours`, `booking`, `price_rule`, `cancellation`.
- Targets: no double booking, search returns real availability in <200 ms, cancellations free the slot immediately, venue can block slots for maintenance.

## 2. The inventory model is the whole problem
- A court's availability is not a row you decrement; it is a set of **intervals over a day in the venue's local time zone**. Store `opening_hours` per court per weekday, exceptions for holidays, and bookings as half-open intervals `[start, end)` in UTC.
- Two intervals conflict if `start_a < end_b AND start_b < end_a`. Enforce with a database **exclusion constraint on `(court_id, tstzrange)`** where supported, or a unique constraint on `(court_id, slot_start)` when bookings are always whole 30/60-minute slots. Whole-slot granularity is the simplification I would propose first: the grid becomes rows, and the database does the conflict work.
- Slot rows are pre-generated per court per day (`court_id, slot_start, status`) and the booking takes a row with `UPDATE ... WHERE status = 'open'` — one row affected means we won, zero means someone else got it.

## 3. Holds and payment
- Selecting a slot creates a **hold** with a unique key on `(court_id, slot_start)` for 10 minutes, released by a TTL job or lazily (a hold whose `expires_at` is past is ignored in the unique index if the index is partial over non-expired rows; otherwise the row is overwritten on the next attempt).
- Payment happens against the hold id, idempotently. On success the hold becomes a booking; on failure or timeout it is released. Never charge before the hold exists, and never book before the charge succeeds without a compensating cancel.
- A waiting list per court and price band offers freed slots in order; an offer expires in 15 minutes before moving to the next person.

## 4. Search over availability
- "Courts near me on Saturday 7pm" is a geo query joined with a slot-existence check. Keep a denormalised `court_availability_day` document per court per day (bitmask of open slots) in a search store, updated on every booking and cancellation via an outbox event. Search filters by geo distance, sport, price, and mask bit.
- Availability shown in search is a hint; the authoritative check is the conditional update at booking time. Say this explicitly — it is what lets search use a replica and still be correct.

## 5. Pricing, time zones and cancellations
- Price rules per venue: peak hours, member discounts, weekend multipliers, all effective-dated. Compute the price server-side at hold time and store it on the hold so the quote and the charge cannot disagree.
- Bookings are stored in UTC; opening hours and "Saturday 7pm" are evaluated in the venue's `tz` with a real time zone library, not by adding offsets. A DST transition day is the classic follow-up.
- Cancellation policy per venue (free before 24h, 50% inside 24h) is a rule evaluated at cancel time; refunds go through the ledger keyed by booking id so a double click refunds once.

## 6. Venue operations
- Venue staff can block slots (maintenance, coaching classes) through the same slot table, so blocks and bookings compete on one constraint.
- An owner dashboard is a read model over bookings and blocks; a nightly job closes out the day and produces payouts.

**Trade-offs to name:** slot rows (simple constraints, fixed granularity) vs interval exclusion (flexible, fiddly); pre-generated slots for next 30 days (fast search, a job that must run) vs on-the-fly conflict queries (less state, slower); holds in the same table (one source of truth) vs Redis locks (faster, can drift).

## 7. Follow-up that separates candidates
"The venue changes opening hours to 6am tomorrow and ten slots that were open disappear." Answer: opening hours are versioned and the slot generator runs per day from the latest version; existing bookings are never deleted, and a mismatch surfaces as an over-opening report to the venue, not a silent double booking.

Full breakdown in the repo: `system-design-sports-court-booking.md`.
