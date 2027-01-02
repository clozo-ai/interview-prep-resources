# Design a salon and spa booking marketplace: the system design interview breakdown

**The prompt:** "A marketplace lets customers book haircuts, nails and massages at 20,000 salons. Each salon has staff with their own calendars and services with different durations. Double bookings are unacceptable and no-shows are expensive. Design it."

The interview is about **booking a person's time (not a fixed slot grid)**, **holds that expire**, and **no-show economics**.

## 1. Clarify in one breath
- A salon has staff; a staff member can perform certain services; a service takes a duration plus buffer.
- Customers search by location + service + time, pick a staff member (or "any"), and pay a deposit or card on file.
- Cancellations, reschedules and no-shows are first-class.

## 2. Availability is computed from intervals
- A staff member's day is a set of busy intervals: shifts (open), existing appointments, time off, breaks.
- Free slots for a service of duration D are gaps in the union of busy intervals that fit D + buffer, generated relative to the salon's timezone and opening hours.
- Store appointments as `(id, salon_id, staff_id, service_id, starts_at, ends_at, state, hold_expires_at, customer_id)` with a B-tree on `(staff_id, starts_at)`.

## 3. Double-booking is prevented by the database, not the UI
- A slot is taken by a **hold** with a TTL, then **confirmed** on payment. Both steps are one conditional insert/update that re-checks the interval.
- On Postgres, an exclusion constraint on `(staff_id, tstzrange(starts_at, ends_at))` with `WHERE state IN ('held','confirmed')` makes an overlap physically impossible - even the hold counts. If the DB cannot express it, take an advisory lock on `staff_id` for the hold duration.
- Expired holds are treated as free on read; a sweeper flips them for tidiness. Never rely on the sweeper for correctness.

## 4. Search for "any staff" is a coverage problem
- For "any staff", the free slots are the union of every qualified staff member's gaps; you only need the earliest few, so compute lazily per candidate staff sorted by availability.
- Geospatial search first narrows salons (geohash/S2 cells within radius), then availability is computed for the shortlisted salons only.

## 5. No-shows are a risk score and a policy
- Each customer accrues a history (completed, cancelled late, no-show). A simple policy charges a deposit above a risk threshold or after N no-shows.
- Reminders are scheduled rows (24 h and 2 h before) with the same cancellation semantics as appointments; a reschedule cancels the old reminders in the same transaction.

## 6. Trade-off to name
- **Interval model vs pre-generated slot grid.** A slot grid (like a movie seat) is trivially lockable but breaks the moment a service has an odd duration or a staff member's shift shifts mid-day. Intervals with an exclusion constraint are correct for variable durations and still O(log n) per booking - choose intervals.

Full breakdown in the repo: `system-design-salon-booking.md`.

**Two customers hold the same 2 pm slot with the same stylist; one hold expires at 2:01 and the other pays at 2:00:59. Which single database constraint settles it?**
