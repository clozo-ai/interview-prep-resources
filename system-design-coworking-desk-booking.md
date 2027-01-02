# Design coworking desk booking: the system design interview breakdown

**The prompt:** "Design desk and meeting-room booking for a coworking chain: members see which desks and rooms are free, book by the hour or day, and walk in and check in with a QR code. No double-booking, and unused bookings should free up."

The interview is about **calendar-style booking over resource inventory that is physical, plus the no-show problem — free inventory nobody uses is worse than no inventory**.

## 1. Clarify in one breath
- Actors: member (web/app), door access system, room display tablet, space ops.
- Objects: `space` (building, floor), `resource` (desk or room, type, capacity, amenities), `booking` (resource, member, start, end, status), `checkin`.
- Targets: 100 buildings × 500 resources; a resource is never double-booked; search availability by day/week in <500ms; check-in is QR + door access within 2s.

## 2. Availability as ranges, not rows
- Bookings are `[start, end)` intervals per resource. "Is it free from 2–4pm" is an overlap query: existing bookings where `start < 4pm AND end > 2pm`. With a GiST/btree index on (resource, start, end) or per-resource bitmask of 15-min slots for the day, both work; the slot bitmap is very fast for day views and enforces no overlap easily since a resource only allows one booking per slot.
- The booking write is the concurrency point: two members clicking the same desk at the same time. Use a database exclusion constraint (Postgres `EXCLUDE USING gist (resource_id WITH =, tstzrange(start,end) WITH &&)`) or a transaction that locks the resource row and re-checks overlap. That makes double-booking impossible at the storage layer, not just in application code.

## 3. Booking types and limits
- Hourly (rooms) vs day pass (desks). Members have plan entitlements: e.g. 10 room hours/month, day passes on weekdays only. Check entitlement at booking and debit on confirm; cancel before start → refund credit, after start → no refund.
- Limits per member (max 2 active bookings per day, max 2 no-shows per month) prevent desk hoarding — state it as a product rule enforced server-side.

## 4. Check-in and no-show release
- A member gets a QR; scanning at the door/display calls `checkin(booking)` which validates the booking is active and within a grace window (e.g. 15 min before to 30 min after start). Door access is withheld until check-in for desks; rooms unlock on booking time + check-in.
- No-show release: a scheduled job at `start + 15 min` releases bookings without a check-in, marking the slot free again; members get a push "your desk is released if you don't check in". This is a state machine: `booked → checked_in | no_show | cancelled | completed`. Releasing must be idempotent and must not clash with a check-in arriving at the same moment (conditional update on status `booked`).

## 5. Walk-ins and search
- Search returns availability "now + next few hours" from the read model (a per-resource daily bitmap cached in memory/Redis, rebuilt from DB writes). Walk-ins book the same path (create booking + immediate check-in). Display tablets at each room show status and allow booking if free — same API, same constraints.
- Building-level views (heatmap of busy desks) are read-only analytics off the event log, not the booking DB.

## 6. What the interview is really checking
- Overlap query / exclusion constraint so double-booking is impossible.
- Entitlements and anti-hoarding limits enforced server-side.
- Check-in-driven no-show release with an idempotent state machine.
- Fast availability reads via cached bitmaps, consistent enough for walking in.

**Trade-offs to name:** bitmap cache (fast, rebuild complexity) vs live overlap query (always right, slower); strict exclusion constraint (safe, needs DB feature) vs app-level locking (portable, error-prone); auto-release no-shows (frees inventory, may annoy late arrivals) vs wait longer; room display booking (convenient, could race) vs app-only.

## 7. Follow-up that separates candidates
"The no-show job releases the desk at 10:15, and at 10:15:02 the original member checks in by QR." Answer: both touch the booking row; the release is a conditional update `WHERE status='booked' AND start <= now()-15min`; if check-in arrives first it flips to `checked_in` and the release finds 0 rows. If release wins, check-in sees `no_show` and the UI offers the next free desk. One state machine, no special-casing.

## 8. The 60-second summary
Bookings as [start,end) per resource with DB-level overlap exclusion → entitlement checks and limits → QR check-in within grace window → scheduled no-show release as a conditional status transition → availability served from per-resource day bitmaps for search and walk-ins.
