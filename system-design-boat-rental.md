# Design a boat rental marketplace: the system design interview breakdown

**The prompt:** "Design a marketplace where people rent boats by the hour or day from private owners and marinas. If the boat is already out on the water when my booking starts, I cannot just call an Uber."

The interview is about **perishable inventory with a hard handoff**, **licence and safety checklists**, and **a booking that must survive a weather cancellation**.

## 1. Clarify in one breath
- Actors: renter, boat owner (or marina operator), captain if one is required, the payment processor, and the weather.
- Objects: `boat`, `listing` (boat + owner + pricing), `availability_rule` (seasonal calendar), `booking`, `handoff_checklist`, `weather_alert`, `payout`.
- Targets: no double-booking of a boat for the same hour; a booking is confirmed in under a second; a trip cancelled for weather is refunded even if the owner is offline.

## 2. Inventory is a calendar, not a counter
- Each boat has a time-ordered availability set: opening hours by weekday, blackout dates for maintenance, and existing bookings. A materialised `day-slots` table per boat (24 or 48 rows per day) makes availability a cheap index scan.
- To hold a slot, write a row keyed by `(boat_id, slot_start)` with a unique constraint. Hold expiry is a `hold_expires_at` column; a sweeper releases expired holds. That one trick removes most double-booking bugs.
- Multi-day rentals span several rows, so create them in one transaction with `INSERT ... ON CONFLICT DO NOTHING`; a partial insert is a failed hold, and you roll back the rows you did insert.

## 3. Booking state machine
`held -> confirmed -> checked_out -> returned -> closed`, with side branches `cancelled_by_renter`, `cancelled_by_owner`, `cancelled_for_weather`, `no_show`. Every transition writes an event; the payments ledger and notifications subscribe to those events rather than poking at booking rows.
- Confirmation happens when payment authorisation succeeds. Authorise at hold, capture at check-out, so a damaged boat still has a charge to attach the deposit to.
- A no-show release is a timer that flips the booking to `no_show` and returns the slot to the calendar.

## 4. Handoffs where there is no cell signal
- A boat on the water is an offline edge. The check-out checklist (fuel level, engine hours, damage photos, signed waiver) is filled on the marina's tablet or the renter's phone and **uploaded later**; the record is created offline with a client-generated id and synced idempotently.
- Condition photos are the dispute evidence. Store them content-addressed with the booking id and timestamp, and never overwrite an earlier set.

## 5. Safety and licensing rules as data
- Requirements attach to the boat and the renter: licence category, minimum age, waiver version. The check runs at booking time against documents verified once and expiring; a versioned rule decides what is required so a new coastal rule does not need a deploy.
- Owner acceptance is optional per listing: instant booking vs request-to-book. For request-to-book the hold has a longer TTL (e.g. 12 hours) and the owner's response is its own transition.

## 6. Weather, cancellation and money
- A weather cancellation is a policy: wind and sea-state thresholds per location, plus a human override by the owner. The policy is data and the decision is recorded with the conditions at the time.
- Refunds are one ledger entry with a reason code; whether the platform fee is refunded depends on policy. A booking is never deleted — cancel it, so the calendar and the ledger stay auditable.

**Trade-offs to name:** slot rows (fast, simple, more writes on long bookings) vs interval ranges (elegant, harder uniqueness); instant booking (growth) vs owner approval (quality); capture-at-checkout (deposit protection) vs charge-at-booking (simpler).

## 7. Follow-up that separates candidates
"Two renters both hold the same boat for Saturday 10am because they clicked within 100 ms." Answer: the unique constraint on the slot row decides the winner; the loser gets a retry inside the same request or an automatic alternative list; the hold sweeper only handles expiry, never correctness.

Full breakdown in the repo: `system-design-boat-rental.md`.
