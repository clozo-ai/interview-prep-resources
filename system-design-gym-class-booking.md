# Design a gym class booking system: the system design interview breakdown

**The prompt:** "Design booking for a gym chain: members see a weekly class timetable across locations, reserve a spot in a class with limited capacity, and join a waitlist when it is full."

The interview is about **capacity that is small and contended**, **recurring schedules per location**, and **a waitlist that must promote people fairly and instantly**.

## 1. Clarify in one breath
- Actors: member, instructor, front desk staff, gym chain admin.
- Events: `class_scheduled`, `spot_reserved`, `spot_released`, `waitlisted`, `promoted_from_waitlist`, `attended`, `no_show`.
- Targets: capacity is never exceeded, a freed spot is offered within seconds, every promotion is fair and logged.

## 2. Timetable is a recurring schedule, not a table of rows
- A class template is `{location_id, class_type, instructor_id, weekday, start_local, duration, capacity, tz}`; a generator materialises concrete `class_instance` rows for the next N weeks.
- Materialising lets bookings point at a stable `class_instance_id`, while the template stays the thing admins edit.
- Editing a template only affects future instances that have no bookings yet; instances already booked keep their time and send a change notification to members if the time changes.

## 3. Capacity and reservations
- Capacity is enforced on the instance row with a conditional update: `UPDATE class_instance SET taken = taken + 1 WHERE id = ? AND taken < capacity`. One winner per free spot, no read-then-write race.
- A reservation is a row `(class_instance_id, member_id, state, reserved_at)` with a unique constraint on `(class_instance_id, member_id)` so one member cannot take two spots.
- Hold-and-expire: a reservation made in the app is `held` for 5 minutes until check-in confirmation or payment if the class is paid; the sweeper releases expired holds and triggers waitlist promotion.

## 4. Waitlist and promotion
- The waitlist is ordered by `(priority, joined_at)`: priority encodes membership tier or a fairness rule, then first-come.
- When a spot opens — a cancellation, an expired hold, or a capacity increase — the promoter picks the head of the queue with a conditional claim (`state: waiting -> offered`), gives them a short offer window (say 10 minutes), and if they do not accept, offers it to the next person.
- Offer windows are timers on a delayed queue; a missed window is not a penalty, and the member keeps their place only if the policy says so — name the policy explicitly.

## 5. Per-location realities
- Each location's timetable is cached at the edge for the "browse this week" page and invalidated on any booking change for that location.
- Walk-ins at the front desk use the same capacity update path as the app, so the two channels cannot oversell together.
- No-show tracking: a member who reserves and does not check in within 10 minutes of the start gets a no-show mark; repeated no-shows lower waitlist priority or temporarily block booking, a policy the admin configures per chain.

## 6. What the data model looks like
- `location`, `class_template`, `class_instance`, `reservation`, `waitlist_entry`, `attendance`.
- Attendance is written once at check-in (QR scan or front desk) and is the only source for no-show marks and instructor utilisation reports.
- A `reservation_event` log (append-only) records every state change with actor and timestamp, which is what the support desk reads when a member says "I lost my spot".

## 7. Trade-offs to name
- **Materialised instances vs on-the-fly generation:** materialised rows make booking simple and stable but need a generator and cleanup; on-the-fly saves storage and makes capacity keys awkward.
- **Strict priority waitlist vs pure first-come:** strict priority favours paying members and can starve others; pure first-come is fair but lets empty spots sit.
- **Long offer windows vs short:** long windows are kinder to members and leave the spot empty; short windows fill classes but frustrate people who are not looking at their phone.

**The one line to land:** capacity lives on a materialised class instance with a conditional increment, and a waitlist that promotes with an expiring claim turns every freed spot into exactly one fair offer.
