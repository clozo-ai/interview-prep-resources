# Design meeting room booking: the system design interview breakdown

**The prompt:** "An office has rooms of different sizes and equipment. People search for a free room for a slot, book it, cancel, and check in when they arrive. No room should ever be double-booked. Design it."

The interview is about **overlap exclusion under concurrency**, **recurring and time-zone-aware slots**, and **the no-show problem** — the part that turns a calendar into a policy.

## 1. Clarify in one breath
- Search: date, start time, duration, capacity/equipment → free rooms.
- Book: hold the slot, confirm, invite attendees, sync to calendars.
- Cancel / reschedule: a booking is an interval that can move.
- Check-in: at the start, the room is "yours" only if you show up within 10 minutes.
- Constraints: rooms are few, demand peaks at 10am and 2pm, the same room cannot be booked twice for overlapping intervals.

## 2. The core problem is one constraint, not a search engine
- A booking is an interval `(room_id, starts_at, ends_at)` and the rule is: **for one room, no two intervals overlap**.
- Postgres has this natively: `EXCLUDE USING gist (room_id WITH =, tstzrange(starts_at, ends_at) WITH &&)`. One index, one insert, the database rejects the overlap. If the interviewer presses on the SQL-free version: a partial unique index over 15-minute buckets (`room_id, slot_start`) works, at the cost of granularity.
- **Insert under the constraint, do not check-then-insert.** "SELECT free rooms, then INSERT" is the race condition they are waiting for; two people pick the last room and both win. The exclusion constraint is the arbiter; the loser gets a 409 and re-searches.

## 3. Recurrence is a rule, not 52 rows you trust
- "Every Tuesday 10:00 for 6 months" is stored as a `recurrence` rule plus the generated instances. Generate instances lazily and materialise each instance as its own bookable row at materialisation time, so the exclusion constraint applies to every occurrence individually.
- **"This and future" edits** rewrite unstarted instances; **past instances are immutable**. State that clearly: the history of a room is not a projection.
- Time zones: store instants in UTC; store the **room's** zone for display and recurrence expansion. A "weekly 10:00" meeting is 10:00 local, so expand in the room's zone and convert. If the org crosses zones, a meeting is pinned to the organiser's zone and the room's zone is what the constraint sees.

## 4. Hold, confirm, cancel
- Booking is two steps: a **hold** (5-minute expiry, inserted as a booking in state `held` — the constraint still protects it) then confirm. The held row is what stops the double booking; expiry is a sweeper setting state `expired`, or a partial index condition `WHERE state IN ('held','confirmed')` with holds dropped on cleanup.
- **Cancel** flips state; the interval is free from the constraint's point of view (filter by state in the partial exclusion index).
- **Reschedule** is one transaction: delete/mark old instance, insert new — if the new slot overlaps, the transaction rolls back and the old booking survives.

## 5. Check-in is what makes the system fair
- At `starts_at`, the booking becomes `awaiting_checkin`. A 10-minute window starts. If nobody checks in (QR on the door, tap in the calendar app, or a URL in the invite), the booking flips to `released` and the room is now free for the rest of the slot.
- **Release is a state change, not a new booking**: the row keeps its history; a partial index only excludes `confirmed/held` ranges so a released tail can be rebooked (`tstzrange(greatest(now(), starts_at), ends_at)` — a released booking frees only what is left).
- Recurring no-shows become a stat per person; two strikes and their recurring booking loses its room automatically. This is the policy layer interviewers love because it turns a data model into a product decision.

## 6. Search and the rest
- Search is a read: for the requested `[start, end)` and filters, select rooms with no overlapping active booking — same constraint, read side. Cache the day grid per (floor, date) for 10-30 s; the only thing that must be exact is the insert.
- **Attendee calendars**: send an iCal invite with the room as a resource; a webhook handles updates and cancellations so a booking cancelled in the room system disappears from the invite.
- **Room display panels**: a tiny endpoint `GET /rooms/{id}/now` returns current and next booking with remaining minutes; polls every 30 s, trivially cacheable.

## 7. Failure and edge cases
- **Double-submit on the button**: idempotency key on the create request; the second call returns the first booking.
- **Two people claiming the same released room at 10:10**: both inserts hit the constraint; one wins, the other gets a conflict and re-searches.
- **DST**: a weekly 09:00 in a zone that springs forward — expanding in local time and converting handles it, expanding in UTC does not (the meeting moves an hour in the wrong half of the year).
- **Room taken offline (repair)**: block the room with a maintenance booking interval; the same constraint then prevents anyone booking it.
- **Large recurring booking vs one-off important meeting**: fairness rule, e.g. recurring bookings cannot claim the same room more than 4 consecutive weeks during peak hours. Say it as a product rule enforced at book time.

## 8. What separates a strong answer
You lead with the exclusion constraint (or a bucket unique index) instead of a search design, you say "insert under constraint, not check-then-insert", you expand recurrence in the room's local zone, and you treat release as a partial-interval state change so the tail is rebookable. The check-in policy is the differentiator — it shows you thought about why rooms are scarce.
