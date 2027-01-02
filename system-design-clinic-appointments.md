# Design a clinic appointment booking system: the system design interview breakdown

**The prompt:** "A clinic network has 500 locations and 8,000 doctors. Patients book appointment slots online; a slot must never be double-booked, a cancellation frees the slot, and reminders go out a day before. Walk-ins and emergency blocks change the doctor's day. Design it."

The interview is about **constraint-backed allocation**, **temporal rules (timezones, recurring availability)**, and **the difference between a hold and a booking**.

## 1. Clarify in one breath
- A **doctor** has an **availability template** (weekly recurring hours, exceptions for leave) that generates concrete **slots** for the next N days.
- A **slot** is either free, held (in checkout, expires), or booked (by one patient for one visit type).
- A booking is confirmed by payment or by policy (insurance-covered visits may need no payment), so a hold must survive long enough to finish that step.
- Reminders are a day before and two hours before, in the patient's timezone.

## 2. Slots are rows, generated ahead, not computed on the fly
- A nightly job materialises slots for the next 90 days from each doctor's template, respecting the clinic's timezone and DST. Booking then touches a real row, not a formula.
- When a template changes, only future **unbooked** slots are regenerated: `DELETE slots WHERE doctor_id=? AND starts_at > now() AND state='free'` then re-insert inside one transaction. Booked slots are never touched.
- A slot row: `(slot_id, doctor_id, location_id, starts_at, ends_at, state, hold_id, hold_expires_at, booking_id)`.
- Unique index on `(doctor_id, starts_at)` prevents the generator from creating twice.

## 3. Allocation is one conditional update
- Hold: `UPDATE slots SET state='held', hold_id=?, hold_expires_at=now()+10min WHERE slot_id=? AND state='free'`. One row affected means you own it; zero means someone beat you and the patient sees the updated list.
- Confirm: `UPDATE slots SET state='booked', booking_id=? WHERE slot_id=? AND hold_id=? AND state='held' AND hold_expires_at > now()` inside the same transaction that inserts the booking row. The expiry check is in the statement, so a hold that expires at the same instant as payment resolves one way only.
- Cancel: `UPDATE slots SET state='free', booking_id=NULL WHERE slot_id=? AND booking_id=?` and write a cancellation row. The conditional predicate stops a stale cancel from freeing a slot that has since been rebooked.

## 4. Holds expire without a sweeper being the source of truth
- Reads treat `state='held' AND hold_expires_at < now()` as free, and a low-priority sweeper flips them back for tidiness. The truth is the timestamp, so a dead sweeper cannot make a slot permanently unavailable.
- The sweeper is `UPDATE slots SET state='free', hold_id=NULL WHERE state='held' AND hold_expires_at < now()` on the small set in the near window.

## 5. Finding a free slot is a range query on the right index
- "Any dermatologist, Tuesday afternoon, near 94110" is `WHERE specialty=? AND location_id IN (...) AND starts_at BETWEEN ? AND ? AND state='free'` served by `(specialty, location_id, starts_at) WHERE state='free'` partial index.
- Cache the search results per (specialty, location, day) for 60 seconds; availability is the one thing people expect to be slightly stale until they click.

## 6. Waitlists, walk-ins, and emergency blocks
- Waitlist: a patient joins a queue for `(doctor_id, date_range)`. When a slot frees, the worker offers it to the first waiting patient with a short exclusive window, and moves on if they do not take it. The offer is itself a hold, so two waiters never get the same slot.
- Emergency block: the doctor blocks 90 minutes - a bulk conditional update that only affects `state='free'` slots, and booked slots inside the block are flagged for rescheduling rather than cancelled silently.
- Walk-in: a separate queue with its own counter; it does not consume a named slot unless the clinic policy says it does.

## 7. Reminders and no-shows
- A reminder job scans `bookings WHERE starts_at BETWEEN now()+23h AND now()+25h AND reminded_day=false` and sets the flag in the same transaction it enqueues the message, so a retried job does not send twice.
- A no-show is written back to the booking; a per-patient no-show count is a soft policy input for future holds (e.g. 5-minute hold instead of 10), not an automatic ban.

## 8. What the interviewer is listening for
- "Slots are materialised rows with a unique `(doctor_id, starts_at)` and allocated by a conditional update" - the constraint is the lock.
- "The expiry timestamp is the truth; the sweeper is only cosmetics."
- "Confirm checks the hold id and expiry inside the same transaction that books."
- "Templates are timezone-aware and regeneration never touches booked slots."
