# Design a ride fare estimate: the system design interview breakdown

**The prompt:** "A rider types a pickup and a destination and sees a price before booking. The price must be the same one charged when they confirm, and it must reflect real road distance, time of day, and demand — within a second. Design it."

The interview is about **a pure-ish pricing service that must be fast and cheap per call**, **quote immutability between estimate and charge**, and **the inputs that keep changing (surge, traffic)**.

## 1. Clarify in one breath
- Input: pickup, dropoff, ride type (economy/XL), time.
- Output: an estimated fare **range** or a price with a `quote_id` and an expiry.
- The estimate is called millions of times a day, often while the user is still typing — so it must be **cheap, cached, and approximate**; the booking call must be **exact and consistent with the quote**.
- Surge, traffic, tolls, and the driver's actual route change the final number — you must say how the gap is handled.

## 2. The pipeline, in order
1. **Geocode / resolve** the pickup and dropoff (address → lat/lng); cache hot addresses.
2. **Route**: call a routing engine (OSRM/Valhalla-like or a provider) for distance and ETA. **Cache by rounded (pickup, dropoff, time-bucket)**: rounding coordinates to ~4 decimals (≈11 m) and a 15-minute bucket makes the cache hit rate jump. Fall back to great-circle distance × a road factor (1.3-1.4) when the router is slow or unavailable — an estimate is allowed to be approximate.
3. **Price** = base + per-km × distance + per-minute × ETA, × surge multiplier × ride-type multiplier + fixed fees (booking, tolls) − promos, then floor at a minimum fare.
4. **Return a quote**: `quotes(quote_id, rider_id, pickup, dropoff, ride_type, distance_km, eta_min, base_fare, surge_multiplier, total, expires_at, pricing_version)`.

## 3. The quote is a contract, not a live price
- The estimate endpoint returns a price **for a short window** (e.g. 5-10 minutes). On booking, the client sends the `quote_id`; the server loads the quote, checks it has not expired and its inputs still apply, and **charges the quoted total** — not a recomputation.
- If the quote expired, re-quote and show the new price to the user before they confirm. Never silently charge a higher number than was shown.
- **Store the quote** because the receipt, disputes, and support all need the exact price shown. The pricing inputs (distance, surge, multipliers) are saved with it — "why did it cost more than the estimate" is a support ticket you will get.
- The final metered fare can differ from the estimate (traffic, detour). Define the policy: **estimate is guaranteed up to the quote's expiry**, then the meter runs; or "the estimate is fixed for the trip". State the choice.

## 4. Surge, the input that moves
- Surge is a **per-geo-cell multiplier** computed from supply/demand (drivers near the cell vs open requests). Cells are small hex/grid buckets; surge is looked up for the pickup cell (and optionally the route's cells).
- Computed by a background job every minute-ish over a geospatial index, published to a **fast key-value cache** (Redis) keyed by cell id — the estimate path reads it with one GET, never computes it.
- **Smoothing and hysteresis**: do not let a cell flip 1.0 → 1.8 → 1.0 in seconds; smooth over a window, and never cancel a surge step the rider already saw in a quote.
- If demand data is stale, fall back to the last value or a neutral 1.0 — an estimate must never fail because surge is unavailable.

## 5. Cost, latency and the call you make ten times
- The same rider types "London St" then edits the destination, so the estimate endpoint is hit repeatedly. **Debounce on the client** (200-300 ms after last keystroke) and **cache quotes** by (rounded pickup, rounded dropoff, ride_type, surge bucket, minute) — identical inputs should not call the router again.
- **Precompute**: popular routes (airports, stations) can be cached as distance/ETA pairs; the router is the expensive dependency, the pricing formula is free. Keep pricing in-process, versioned constants (a `pricing_version`), not a per-call config fetch.
- **Degrade, do not fail**: router timeout 300 ms → great-circle fallback; surge cache miss → 1.0; quote store down → refuse to quote rather than quote-and-lose-it (a quote you cannot honour is worse than a spinner).
- Rate-limit per user/IP to stop scraping — competitors love a pricing oracle.

## 6. Edge cases to name
- Rider walks the pickup pin and the price changes: new quote, new id; the old one is not valid for the new location.
- Two ride types compared side by side: one call per type, or a batched estimate returning all types at once (cheaper router call) — say which.
- Currency, rounding and local tax rules: per-city pricing config, rounded to the local minor unit; taxes included or added at checkout — say it.
- Promo applied at estimate: reserve/validate the promo at booking, not at estimate, or promos get double-used.
- A surge changes between quote and booking **within** the quote window: honour the quote (that is what the window is for).

## 7. What separates a strong answer
The estimate as a **cheap cached path with a router behind a fallback and surge behind a cache**, the price returned as a **stored, expiring quote that booking honours instead of recomputing**, an explicit policy for metered-vs-fixed final fare, surge as a smoothed per-cell lookup with hysteresis, and cache keys built from rounded coordinates and time buckets. That is the difference between "call Google Maps and multiply" and a pricing system that survives real traffic and real disputes.
