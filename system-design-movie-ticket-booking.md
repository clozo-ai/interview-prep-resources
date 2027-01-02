# Design movie ticket booking: the system design interview breakdown

**The prompt:** "A new film opens on Friday. 40,000 people try to book the same IMAX screen at the same second. No seat can be sold twice, and a booking that times out must not hold seats forever. Design it."

The interview is about **seat-level concurrency**, **holds with expiry**, and **the difference between browsing a show and owning a seat**.

## 1. Clarify in one breath
- A **theatre** has **screens**; a screen has a **seat map**; a **show** is (movie, screen, start time).
- Booking picks **specific seats** — that's why a cinema question is not a ticketing question.
- Flow: browse shows → pick seats → **hold** → pay → **confirm**. The hold is the whole game.
- Seats are scarce, demand is bursty at showtimes, and most seats should never be contended.

## 2. Data model and the one constraint that matters
- `seat_alloc(show_id, seat_id, status, hold_id, expires_at)` with a **unique constraint on (show_id, seat_id)** for the active rows.
- Holds are rows, not in-memory locks — a hold is `status=held, hold_id, expires_at`. Confirming flips it to `sold`. Expiry frees it.
- **Never check-then-insert** ("is it free? then book") — that race is how you sell the same seat twice. Insert under the unique constraint and treat a duplicate-key error as "seat gone".
- Better still, an **exclusion/partial unique index** on active rows so that the DB, not the app, is the arbiter.

## 3. The hold lifecycle
- Hold creation is atomic across the selected seats: one transaction inserts all of them or none. Partial success ("3 of 4 seats") is a support nightmare — say you make it all-or-nothing.
- **Hold TTL is short** (5-10 min), enforced by expiry timestamp and by a sweeper that releases expired holds; the read path also treats an expired hold as free, so no seat is lost if the sweeper lags.
- **Payment is idempotent**: confirm with the payment reference; confirming twice is a no-op; a paid booking whose hold expired mid-payment is honoured only if the seat is still free (rare) or rolled to a voucher.
- Confirm and expiry can race: use a **single conditional update** (`UPDATE ... WHERE hold_id=? AND (status='held') AND expires_at > now()`), and check rows affected.

## 4. Browsing vs booking
- The seat map is read constantly. Serve it from a **cached per-show map** (seat → status) with a short TTL and let the write path invalidate; a 1-2 s stale "available" is acceptable because the hold is the real arbiter.
- **Thundering herd on a new show**: the open of a hot show is a flash sale — protect with a queue or a per-show limiter, and pre-seed the cache so reads don't hit the DB.
- Held/sold seats are a **delta stream** pushed over WebSocket so the map updates live for everyone else; reconnect sends a fresh snapshot.

## 5. Pricing and edges
- Prices vary by seat class, day, time and demand; the **price is locked with the hold** so a re-price never changes what the user is about to pay.
- **Group and family seats** — adjacency matters; a "best available pair" search runs against the same free-seat set.
- Refunds/cancellations release a seat back to `available` and it can be re-sold right up to showtime.
- **Overselling a whole screen** (for a partner selling on another channel) needs a seat-hold API shared between channels — the unique constraint is the only thing that saves you.

## 6. What separates a strong answer
Seats allocated by a database constraint under a hold row rather than by an application check, holds that expire with a single conditional update resolving the confirm-vs-expiry race, payment idempotency, a cached read path with a delta push so the map stays live, and prices locked to the hold.
