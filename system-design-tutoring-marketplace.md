# Design a tutoring marketplace: the system design interview breakdown

**The prompt:** "Design a marketplace where students book one-to-one tutoring sessions with tutors, per hour or in packages, and the platform takes a cut."

The interview is about **two calendars that must intersect without double-booking**, **time zones and recurring availability**, and **money that moves only after a session actually happens**.

## 1. Clarify in one breath
- Actors: student, tutor, platform (commission, refunds).
- Core objects: `tutor_profile`, `availability_rule`, `booking`, `session`, `payout`.
- Targets: no tutor is booked twice at the same instant, a student can find a slot in their own time zone, a cancelled session refunds by policy.

## 2. Availability is a rule, bookings are instants
- A tutor publishes recurring availability as rules in the tutor's home time zone: `{weekday, start_local, end_local, tz}`, plus explicit exceptions (holidays, blackout dates).
- A search request asks: "give me slots for this student's [start, end) window". The service expands rules into concrete UTC intervals for that window only, then subtracts existing bookings and exceptions.
- Store availability as rules and keep a short-lived materialised slot cache per tutor for the next 14 days; rules change rarely, bookings change often.

## 3. Booking without double-booking
- A booking holds a slot for a few minutes while the student pays: a reservation row keyed by `(tutor_id, start_utc)` with a unique constraint and a `hold_expires_at`.
- Confirmation converts the hold to a confirmed booking in one conditional update. If two students race, the unique key lets exactly one hold win and the other gets "slot taken" and a ranked list of alternatives.
- Sessions that cross DST boundaries are stored as UTC instants; the local time shown to each party is computed from their own zone at render, never stored as wall-clock text.

## 4. Matching and search
- Search ranks tutors by subject, level, language, price band, rating, and availability overlap with the requested window; availability filter runs after the text filter so the index only needs tutor attributes.
- Ratings are a Bayesian average (a new tutor with five 5s does not outrank a tutor with 300 reviews at 4.9) and only count sessions marked `completed`.
- A "next available" slot is a denormalised field on the tutor search document, refreshed when a booking or rule changes, so the card can show it without a second query.

## 5. Session lifecycle
- `booked -> started -> completed | student_no_show | tutor_no_show | cancelled_by_student | cancelled_by_tutor`.
- The video room link is generated per session and only valid from 10 minutes before to 15 minutes after the start; attendance (both parties joined) is recorded from the room's webhook.
- Completion is decided by attendance plus the tutor's end-of-session mark; a student can dispute within 48 hours, which freezes the payout for that session.

## 6. Money
- Payment is captured at booking into the platform's merchant account; the tutor's share is a ledger entry that becomes payable only when the session completes.
- Refund policy is a function of state and time: cancel > 24h before start = full refund, inside 24h = 50%, student no-show = none, tutor no-show = full refund plus a tutor reliability hit.
- Payouts run weekly per tutor as a batch of payable ledger entries; a dispute or refund on a completed session creates a reversing entry instead of editing the original.

## 7. Trade-offs to name
- **Holds vs optimistic booking:** holds give a clean payment flow at the cost of dead slots; optimistic booking is faster and needs a reconciliation for the loser.
- **Rules-based availability vs explicit slot rows:** rules stay small and correct across time zones; explicit rows are simpler to query but explode over a year.
- **Instant book vs request-to-book:** instant book converts better; request-to-book fits high-ticket tutors who screen students.

**The one line to land:** availability is a recurring rule in the tutor's zone, a booking is a unique-constrained UTC instant, and the platform holds money in a ledger until a session's attendance says it really happened.
