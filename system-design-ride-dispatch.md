# Design ride dispatch (matching riders to drivers): the system design interview breakdown

**The prompt:** "A rider taps 'Go'. Ten thousand drivers are online in the city. Match the rider to the best nearby driver in seconds, with a driver never holding two trips. Design it."

The interview is about **a live, changing supply map**, **matching under time pressure**, and **a lock that is allowed to expire**.

## 1. Clarify in one breath
- **Supply**: driver locations stream in constantly (every 2-5 s while online). **Demand**: ride requests arrive with a pickup point.
- Matching is **optimisation under a deadline**: nearest, ETA, rating, vehicle type, and fairness to drivers all compete.
- A driver must be **offered one trip at a time**; a rejected/expired offer returns them to the pool.
- The pool is a city; the problem shards by **geographic cell**.

## 2. The live supply map
- Geohash or S2 cells at a chosen resolution (~city-block). Each cell holds the drivers currently in it; drivers move between cells on each location ping.
- Keep the map in memory (Redis / a dedicated service) with a **TTL per ping** — a driver whose phone dies drops out of the pool by expiry, not by a cleanup job.
- **Location writes are the volume**: batch pings per driver, and fan out to one in-memory cell store. Don't write every ping to a disk database.
- Drivers near a cell boundary belong to several neighbouring cells for lookup — a ride request queries the rider's cell and its ring of neighbours.

## 3. Matching in two steps
- **Candidate set**: query the rider's cell and neighbours, filter by vehicle type, availability, radius; score by pickup ETA (from road distance, not straight line), rating, and direction of travel.
- **Offer, don't assign instantly**: send the trip offer to the top driver with a short TTL (10-15 s). If accepted, lock them; if declined or expired, move to the next candidate (with a cap on how many offers and a total deadline, e.g. 60 s, before telling the rider "no drivers nearby").
- **Locking**: driver state is `available → offered(ride_id, expires_at) → on_trip`. The offer is a conditional update (`WHERE status='available'`), so two riders racing for one driver can't both win.
- Expiry returns the driver to `available` automatically; if the rider is gone by then, the offer is void. This is the same hold-with-TTL pattern as a seat.

## 4. When matching gets hard
- **Marketplace ratio**: at 2x demand, every free driver is contested. Add **surge pricing** (raise price for the cell), a **queue** (rider waits for the next freed driver in arrival order), and show an honest ETA.
- **Global optimum vs greedy**: for normal volume greedy (nearest) is fast and good; for dense events, batch matching every few seconds (assign many riders at once with a bipartite matching) beats greedy. Say which you pick and why.
- **Driver fairness**: rotate who gets offered first by time-since-last-trip, not only distance — otherwise the closest driver gets every trip.
- **Scheduled and pooled rides** are separate matching paths; pooling matches riders going the same way.

## 5. The trip after the match
- Once accepted, the trip record owns the state (`driver_id, rider_id, status, pickup, dropoff`) and the location stream switches to **trip tracking** (trip_id → live route) for ETA and the rider's map.
- **ETA re-estimation** on the trip uses live traffic; the rider sees the number move and that's expected.

## 6. What separates a strong answer
A cell-sharded in-memory supply map with TTL-based presence rather than disk writes, a candidate-then-offer flow with conditional-update locking and hold expiry so a driver is never double-booked, an explicit total deadline with an honest "no drivers" fallback, and honest engagement with marketplace dynamics — surge, queue, fairness rotation, and when batch matching beats greedy.
