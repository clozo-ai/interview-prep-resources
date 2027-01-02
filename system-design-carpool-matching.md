# Design a carpool matching service: the system design interview breakdown

**The prompt:** "Design carpooling for a large city: drivers post a trip (origin, destination, departure time, seats), riders search for a match, request a seat, the driver approves, and both see the route. Rides happen at a fixed time, not on demand."

The interview is about **matching along a route with time windows and a small, human-approved group — not a dispatch problem**.

## 1. Clarify in one breath
- Actors: driver (posts trip, approves requests), rider (searches, requests seat), notification service, payment (optional split).
- Objects: `trip` (driver, origin, destination, departure window, seats_total, seats_taken), `request` (rider, pickup, dropoff, status), `route` (polyline).
- Targets: search over trips leaving in the next few hours near the rider; never sell the last seat twice; matching quality matters more than speed (a ride is booked minutes/hours ahead).

## 2. Search: geo + time + route overlap
- Candidate trips are those whose origin is within a radius of the rider's pickup and departure time within a window (e.g. ±1h). Index trips by geohash of origin and time bucket (hour) — a rider search is `geohash neighbors × 3 time buckets`.
- Then filter by **route overlap**: does the trip polyline pass near the rider's dropoff? Use a cheap corridor test (buffer the polyline, check both points inside) before computing detour cost. Detour = added distance/time over the driver's route; reject above a threshold the driver sets (e.g. max 15 min).
- Ranking: smallest detour, closest departure to the rider's requested time, driver rating. Cache "trips from this area for this hour" briefly; the rider list refreshes on search anyway.

## 3. Seat reservation: small inventory, one winner
- `seats_taken` on the trip row is the counter. A rider's request either reserves nothing (pending approval) or holds the seat with a TTL. The clean model: request creates `pending` with a reservation that expires in e.g. 30 minutes; driver approval converts it to `confirmed`; if more requests than seats, the driver picks and the rest are auto-declined.
- Approve is a conditional update: `UPDATE trip SET seats_taken = seats_taken + 1 WHERE id=? AND seats_taken < seats_total` — one winner for the last seat; a rejected approval returns `seats_taken` in the same transaction as the request decline.
- Cancellation frees the seat and notifies the waitlist (first-come first-served) — a short queue of pending requests per trip.

## 4. Route and pickup ordering
- Multiple riders along the route need a pickup order: optimise the order for total detour (TSP on a handful of points is trivial) and re-optimise when a rider is added or cancels. Show the driver each stop with an ETA; because rides are pre-scheduled, a small detour recalculation at departure time is enough.
- Location sharing during the ride (driver and riders see each other) is ephemeral: a short-lived location channel keyed by trip id, not persisted history.

## 5. Trust and safety
- Driver verification (licence, vehicle) and rating; riders also rated. No-show tracking: a rider who doesn't show loses a small score; drivers see it. Phone numbers are masked through a relay number until the driver approves.

## 6. What the interview is really checking
- Geo + time indexing with a cheap route-overlap filter and detour scoring.
- Conditional seat inventory and TTL holds with one winner per seat.
- Pickup ordering as a small TSP with re-optimisation, not a routing engine.
- Trust features: verification, ratings, masked contact.

**Trade-offs to name:** auto-approve (fast, no driver control) vs driver approval (safer, slower); hold seat on request (avoids double sell, blocks seat for 30 min) vs no hold (driver approves two requests, second fails); exact polyline overlap (precise, expensive) vs corridor bucket (cheap, approximate); in-app location sharing (simple) vs SMS fallback.

## 7. Follow-up that separates candidates
"A trip has 2 seats and 5 requests; the driver approves 3 quickly." Answer: `seats_taken < seats_total` is checked atomically on each approval; the third approval updates 0 rows and the UI disables approve once seats are full (the count on screen may be stale, so the write must condition on the counter, not on the screen).

## 8. The 60-second summary
Trips indexed by geohash + hour bucket → rider search filters by corridor overlap and ranks by detour → requests hold/reserve via conditional counter and TTL → approvals one winner per seat → pickup order re-optimised on changes → trust via verification, ratings, masked contact.
