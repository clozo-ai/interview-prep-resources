# Design a museum ticketing and timed-entry system: the system design interview breakdown

**The prompt:** "Design ticketing for a large museum: timed-entry slots, member passes, group bookings, and a rotating blockbuster exhibition that sells out in minutes."

The interview is about **controlling people per fifteen minutes**, **a capacity model across exhibits**, and **a flash sale on tiny inventory without overselling**.

## 1. Clarify in one breath
- Actors: visitor, member, group organiser, museum staff at the door, curatorial team.
- Objects: `venue`, `exhibition`, `slot` (time window with capacity), `ticket`, `pass` (membership), `scan` (door check), `group_booking`.
- Targets: never oversell a slot; a door scan accepts a valid ticket in under a second even on flaky Wi-Fi; building capacity and gallery capacity both hold.

## 2. Two inventories, one constraint
- General admission is building capacity per window; a special exhibition inside it has its own finer window. A general ticket reserves building capacity only; a special ticket reserves both, so the special allocation is a *pre-reserved* slice of building capacity rather than a race at sale time.
- Keep slot counters as `capacity`, `sold`, `held` and decrement with `UPDATE ... SET sold = sold + 1 WHERE slot_id = ? AND sold + held < capacity` — a conditional update, no read-then-write.

## 3. A blockbuster sale
- When a popular exhibition opens, traffic spikes 100x for a few minutes. Put a virtual waiting room in front of the sale; admitted visitors get a signed token that briefly authorises a checkout attempt, and a tokenless checkout is rejected. Wait-room state is a counter per time bucket, admitting a visitor whenever a bucket frees.
- Idempotency: each checkout carries a client key, and the payment intent is created once per key so a double tap never books two tickets.

## 4. Members and passes
- A membership is a `pass` with entitlements (free entry, guest allowance, discount on specials). Booking with a pass decrements its entitlement in the same transaction as the ticket issue, with an effective-date check on the membership.
- Members get an early sale window: the sale has `member_from` and `public_from` timestamps, and eligibility is a single comparison rather than a special code path.

## 5. The door
- A ticket is a signed QR payload (ticket id, slot, signature). The scanner verifies the signature offline, checks the slot window against the local clock with a grace tolerance, and records the scan locally. Scans sync when online; the server is the authority on "already used", so a re-entry is flagged only after sync.
- To stop a screenshot being shared, the QR can include a rotating short code shown only in the app, validated by the scanner against the server when online.

## 6. Group bookings and refunds
- A group booking is a set of tickets under one order with its own invoice and a deposit; partial attendance is allowed and only unfulfilled tickets are refunded within policy.
- Refunds return slot capacity immediately (so the slot can be resold) but keep the ticket row as `refunded` for audit.

**Trade-offs to name:** offline-verifiable QR (resilient door) vs online check (stops sharing); virtual waiting room (protects the database) vs direct sale (simpler); pre-reserved special allocation (correct capacity maths) vs a flexible pool (better last-minute utilisation, harder accounting).

## 7. Follow-up that separates candidates
"On the blockbuster's opening morning the building hit capacity at 11:00 and special-exhibition holders with a 10:00 slot were turned away." Answer: special-holder capacity is reserved inside the building count, so admission control checks the entitlement type before the global counter and re-admits special ticket holders.

Full breakdown in the repo: `system-design-museum-tickets.md`.
