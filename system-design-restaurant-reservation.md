# Design a restaurant reservation system: the system design interview breakdown

**The prompt:** "Restaurants publish their tables and available times. Diners search, book a slot, cancel or modify it, and show up. A table can never be booked twice. Design it for 10,000 restaurants."

The interview is about **availability that is a computed grid rather than a table of free slots**, **the hold under concurrency on a scarce resource**, and **the no-show that everyone in the industry is actually solving**.

## 1. Clarify in one breath
- Restaurants define floor plan (tables with seats), opening hours, service periods, slot length, and turn time (how long a table is held).
- Diners search by date, time, party size and area → a list of available restaurants and times.
- Book → a **reservation** (guest, party, table or table type, slot) → confirm; the guest can cancel/modify; reminders go out.
- Constraints: 10,000 restaurants × dozens of tables; search is read-heavy; writes are bursty (Friday 7pm); two diners must never get the same table and slot.

## 2. Do not store "free slots" as rows
- Derive availability from **what the restaurant is** (floor plan + hours + turn length + blackout dates) minus **what is booked** (reservations in that window).
- `restaurants`, `tables(id, restaurant_id, seats, zone, joinable_group)`, `service_periods(restaurant_id, dow, start, end, slot_minutes, turn_minutes)`, `reservations(id, restaurant_id, table_id, starts_at, ends_at, party_size, status)`.
- Availability is a computed grid: for a requested window, `free(table) = no active reservation overlapping [start, start+turn)` with `seats >= party`. Computing it per request from the reservation table is one indexed query per restaurant — store the result **per (restaurant, date) in a cache** for a minute, invalidated on a write for that restaurant.
- The alternative — a `slots` row per (table, time) with `booked` boolean — is simpler on read, but it has to be regenerated whenever hours change and it makes "party of 6 joins two 4-tops" painful. Say why you chose what you chose.

## 3. The booking write is the concurrency point
- One scarce resource: a table for a time window. The write must be atomic — **insert under an exclusion/unique constraint**, not "check then insert".
- Simplest that works: `UNIQUE (table_id, starts_at)` per slot-grid point if you materialise slots in the grid for the booking write only; or in Postgres an exclusion constraint on `(table_id, tstzrange(starts_at, ends_at))` filtered to active states. The unique index on (restaurant_id, table_id, date, slot_key) is the pragmatic interview answer.
- **Party size → which table**: pick the smallest table that fits; for large parties, a joinable group of two tables. The choice is part of the transaction — pick then insert; if the insert conflicts, try the next candidate within the same request (a short retry loop over candidates, not a global lock).
- **Hold then confirm**: a reservation row in state `pending` while payment/deposit is collected; it protects the table for the hold window (5-10 min) and a sweeper expires it. The constraint covers `pending` and `confirmed`, so a held table is not offered to someone else.
- **Modify** is one transaction: mark old, insert new; if the new slot conflicts, roll back and keep the old.

## 4. Search: many restaurants, one query each, cached
- `GET /search?lat&lng&date&time&party=4`: candidates from a geo index (the restaurants within radius that serve that time), then for each candidate a cheap availability check — ideally a **precomputed per-restaurant availability snapshot** refreshed every minute (a small denormalised JSON: "for the next 7 days, per service, first free time per party bucket").
- If you must compute on the fly, cap at the top N candidates and fan out concurrently with a timeout — never query 200 restaurants sequentially.
- Results are cached for 30-60 s by the full query key. The cache is allowed to be slightly stale; the **booking write is what must be exact** — so search can say "19:30" and the booking can return "just gone", and the UI offers the next time.
- Filters (cuisine, rating, price) run before the availability check — do not compute availability for restaurants the user will never see.

## 5. No-shows are the real business problem — name it
- **Confirmation nudge** (24h and 2h before) with a one-tap "still coming / cancel" link — a signed token in the email/SMS so no login is needed.
- **Deposits or card holds for large parties / peak slots** — a pre-auth captured on no-show; a policy per restaurant, stored as config.
- **Release on late arrival**: if the party is 15 minutes late with no response, the table is released; the same "release is a state change" trick — a released reservation frees only its remaining tail.
- **Waitlist**: when a slot is taken, offer "notify me"; on cancel, the first waiting party gets a short exclusive link (10 minutes) to claim it before the slot goes back to general availability.
- **Reliability score per guest**: no-show counts feed a soft rule (deposit required for frequent no-shows). State it as a product rule, not a judgement.

## 6. Edge cases and failure
- **Two diners book the last 19:30 four-top at once**: the insert conflict resolves it; one gets the slot, the other gets a 409 with the nearest alternative.
- **Restaurant changes its hours / closes early**: future unseated reservations must be re-checked by a job that flags conflicts and notifies guests; past ones are untouched.
- **Time zones and DST**: restaurants are physical places — store opening hours in the restaurant's **local** time zone, store reservation instants in UTC, and compute the grid in local time. Expanding "every Friday 19:00" in UTC is wrong twice a year.
- **Walk-ins**: the restaurant's host app shows the same grid, so walk-in seating decrements availability the same way as a booking.
- **Capacity cut (a table broken)**: deactivate the table and re-check the day's reservations against it; the same conflict job handles it.
- **A restaurant is slow to respond** (their tablet): bookings are authoritative on your side; the host app syncs, and the restaurant cannot "un-book" silently — an explicit status change with a reason.

## 7. What separates a strong answer
Availability **derived and cached** rather than a mutable slot table, the booking as a **single atomic insert under a unique/exclusion constraint with candidate selection inside the transaction**, search that is allowed to be a minute stale while the write is exact, holds as rows the constraint protects, and the no-show machinery (nudges, deposits, late release, waitlist with exclusive claim links) which is what a restaurant actually buys. That is the difference between a calendar and a reservation system that keeps tables full.
