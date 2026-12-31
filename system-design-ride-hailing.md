# Design a ride-hailing app (Uber-style): a system design interview breakdown

Ride-hailing is a good interview prompt because it forces you to deal with **moving data**: drivers change location every few seconds, matching happens in real time, and the state of a trip has to be consistent across two phones and a dispatch system.

## 1. Requirements

**Functional**
- A rider requests a ride from A to B and sees an ETA and price.
- Nearby drivers are matched, and either side can cancel within a window.
- Both sides see each other's location during the trip; the trip has a clear start, end and fare.

**Non-functional**
- Location updates at ~1 per 4 seconds for active drivers; matching latency under a few seconds.
- The trip state must never fork (two drivers assigned to one trip).
- Read-heavy: 100k+ active drivers, a few thousand requests per second at peak.

Numbers matter here: say "500k active drivers x 1 update per 4 s is about 125k location writes/second" out loud before you pick a store.

## 2. API sketch

```
POST /rides            { pickup, dropoff, ride_type } -> { ride_id, status, eta, price_quote }
POST /rides/{id}/accept { driver_id }  (idempotent per ride)
POST /drivers/location  { lat, lng, heading, ts }   (high frequency, small body)
GET  /rides/{id}        -> { status, driver, eta }
```

`POST /rides` returns a `ride_id` in `searching` state immediately and matching runs asynchronously; the rider app subscribes over WebSocket, so there is no long-poll to time out.

## 3. Location and geospatial index

You need "find drivers within 2 km of a point, updated every few seconds". Options to name:

- **Geohash / grid cells** in memory (Redis with geo commands, or a sharded in-memory store): the point maps to a cell; look up the cell plus its 8 neighbours. Simple, fast, good enough - and you can move the grid resolution per city.
- **H3 / S2 cells**: better shape behaviour and a hierarchy, slightly more work. Say H3 if you want to show depth.
- **Redis GEO** for a single city; shard by city when the world gets big.

Do **not** put driver locations in the trip database: this is hot, ephemeral, loss-tolerant data, which means an in-memory store with TTL, and a driver disappears when their heartbeat stops.

## 4. Matching and dispatch

The matching loop for a ride:

1. Find candidate drivers in nearby cells who are `available`.
2. Rank by ETA (not straight-line distance: use road ETA), then by rating, then by fairness so one driver does not get every ride.
3. Offer the ride to one driver at a time with a short timeout (say 15 s), then the next. Offer to several in parallel only if your acceptance rate is low enough to justify the race.

**The consistency detail**: accepting a ride must be a conditional update - `UPDATE rides SET driver_id = ? WHERE id = ? AND driver_id IS NULL AND status = 'searching'`. One row wins. The same statement is the answer to "what if two drivers accept at once?".

## 5. Trip state machine

```
requested -> searching -> driver_assigned -> driver_arrived -> in_progress -> completed
                 |               |                |
                 +-> cancelled <-+----------------+
```

Each transition is guarded by the current state and logged with a timestamp. The driver app is the source of truth for arrival and start; the server rejects transitions that skip a step (a `completed` trip that was never `in_progress` is a bug signal). For payments, put the fare computation behind an idempotent `ride_id` key so a retry does not double-charge.

## 6. Pricing, ETA and surge

- ETA: precompute road-network travel times per cell-pair in a grid, then interpolate. Recomputing a real route per request is too slow.
- Surge: per cell, based on demand/supply over a rolling window; publish it to the pricing service, not computed per request.
- Quote is fixed at booking within a validity window; say what happens when a trip is longer than the quote (time + distance components).

## 7. Failure modes to name yourself

- **Location store down**: matching degrades to last known location, then to a cross-cell scan; rider sees a longer ETA, not an error.
- **Driver app offline mid-trip**: server marks the trip `stale` after N missed heartbeats and asks the rider to confirm completion.
- **Duplicate request from the rider's phone** (double tap): an idempotency key on `POST /rides` returns the same ride.

## 8. Follow-ups

- "How do you show the driver's live location to the rider?" - fan-out over the trip's WebSocket channel, throttled to once every 2-3 seconds; never a database read per update.
- "How would you shard?" - by city or geohash prefix, because every query is geographically local.
- "How do you prevent fake GPS?" - compare device-reported path with road-matched path, and flag jumps faster than plausible.

Say the geospatial index choice, the conditional accept and the state machine before you draw any boxes - those three carry the round.

Free worked interview questions: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-38)
