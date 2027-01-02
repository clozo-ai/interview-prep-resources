# Design a driving test booking system: the system design interview breakdown

**The prompt:** "Learners book practical driving tests at test centres with examiners. Design the booking system."

The interview is about **scarce slots with two resources that must line up, a no-show problem, and a reschedule flow people abuse**.

## 1. Clarify in one breath
- Actors: learner (the candidate), instructor (optional, sometimes books on behalf), test centre, examiner (a person with a licence for test types), operations staff.
- Objects: `candidate` (id, licence type, theory pass date, previous attempts), `test centre` (address, bays, opening hours), `examiner` (id, qualified test types, shift roster), `slot` (centre, start time, duration, examiner, state), `booking` (candidate, slot, fee, state), `result`.
- Targets: no double-booking of a slot or an examiner; rare slots offered fairly; no-shows reduced; reschedules audited (there is a real market in bots grabbing slots).

## 2. A slot needs a centre, a time and an examiner - all three
- Model `slot` as the held reservation of (centre, start, duration, examiner). Creating slots is a batch job: expand each centre's opening hours by the examiner shift roster and the bay count. Two resources (examiner and bay) must be free at once, so a slot is created only when both are, and its id is `(centre, start, examiner)` derived.
- Slot duration varies by test type (car ~40min, motorcycle ~30min). Store the duration on the slot, not on the calendar query, so overlap checks are simple range arithmetic on a materialised list.
- Consider holding slots in a relational table with a unique constraint on `(examiner_id, start_time)` and `(centre_id, bay_id, start_time)` - the database makes double-booking impossible even under concurrency. This one line often decides the interview.

## 3. Booking is a short transaction with a hold
- The candidate picks a slot -> the booking is created `pending` and the slot moves to `held` with a `hold_expires_at` (say 10 minutes for payment). A background sweeper releases expired holds. Only on payment confirmation does the booking become `confirmed`.
- Idempotency key on the payment callback so a retried webhook cannot confirm twice or create a second booking.
- Waitlist: when there is no slot, the candidate joins a waitlist for (centre, date range, test type). Cancellations offer the freed slot to waitlisted candidates in a fair order (by booking date or a lottery for high-demand centres), with a short acceptance window. This is a classic interview follow-up: the fairness policy is a decision you state, not an algorithm you pretend is neutral.

## 4. Cancellations, no-shows and the reschedule-abuse problem
- A cancellation frees the slot and, if it is within 3 days, forfeits most of the fee. Wait - do not encode refund policy as hard-coded numbers: reference a dated policy version.
- Reschedule is just cancel + rebook but with a per-candidate counter (attempts within a period). Bots grab slots - you defend with rate limits per candidate, a CAPTCHA on release-to-book for hot slots, and a per-candidate maximum of active bookings. Say that you keep a candidate's *position* in the waitlist on reschedule only if the policy says so.
- No-show: if the candidate does not check in by the slot start, the slot is marked `no_show`, the booking `failed_attendance`, and the examiner is freed at start+grace - which lets operations fill a same-day gap from a walk-in or very-late waitlist.

## 5. Results and repeat attempts
- After the test, the examiner records a result (pass / fail with fault codes) on a tablet that must work offline: an app that queues locally and syncs, keyed by booking id, idempotent on sync. Result recording must not depend on connectivity - the examiner is in a car.
- Repeat attempts: a failed result sets a minimum wait (e.g. 10 days) before the next booking. This is a rule evaluated at booking time, from the candidate's attempt history, not stored as a date on the candidate that goes stale.
- Certificates and licence issuance flow from the pass result as an event; the test system does not own the licence database but emits the event that triggers it.

## 6. Reporting, fairness and scale
- Demand modelling is a big part of the real system: per-centre backlogs drive where to add examiner shifts. That is a read-only analytics path over booking and result history, separate from the transactional store.
- Location search for nearby centres uses a geo index; but the availability query is the expensive part. Precompute per-centre availability counts per day and refresh on every booking/cancel event, so the map shows "12 slots" without a range scan per centre.
- Peak load is opening of a booking window for a popular centre: a virtual waiting room (a token bucket with queue position) keeps the booking database from melting, rather than letting 100k people hit the unique constraint at once.

## 7. What the interview is really checking
- A slot is a reservation of two resources at once, made race-free with unique constraints.
- Holds with expiry, idempotent payment confirmation, and a sweeper.
- Waitlist fairness policy stated explicitly; reschedule abuse answered with counters and limits.
- Offline-first result recording from the examiner's tablet.
- Availability precomputed per centre-day, and a waiting room for bursty window openings.
