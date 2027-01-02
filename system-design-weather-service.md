# Design a weather service: the system design interview breakdown

**The prompt:** "A weather app serves forecasts for 200 million users. Weather data arrives from a handful of upstream providers every few minutes. Users expect a forecast for their current location to load in under 200 ms. Design it."

The interview is about **a fan-out that is the inverse of usual web traffic** - few writers, millions of readers, data keyed by geography and time - and about **how stale data is allowed to be**.

## 1. Clarify in one breath
- Upstream feeds: global model output (gridded, every 1-6 hours), radar/satellite tiles (every 5 minutes), station observations (every minute, point data).
- Queries: "forecast for lat/lon" (current, hourly, 10-day), "alerts for my region", "radar tile x/y/z".
- Read:write ratio is millions to one. Almost everything is cacheable.

## 2. The grid is the data model
- Models produce data on a lat/lon grid at fixed resolutions. Store it as tiles/arrays keyed by `(model_run, variable, level, z, x, y, t)` - not as per-city rows.
- A user's lat/lon is snapped to a grid cell (or interpolated from 4 neighbours). That single decision means the number of distinct answers is bounded by grid cells, so the cache hit rate is high and the cache key is coarse.
- Store the raw gridded output in object storage (GRIB/NetCDF or converted arrays), and a derived "point forecast" table only for high-traffic cities if interpolation proves expensive.

## 3. Two pipelines: ingest and serve
- **Ingest:** a scheduled job notices a new model run, downloads it, validates (schema, timestamp, units), converts to our tile format, writes to object storage, then flips an `active_run` pointer for that model. Readers always read the active run - no partial mix of old and new run.
- **Encode once, serve many:** precompute tiles (temperature, precipitation, wind) as PNG/vector tiles and cache them at the CDN edge. The origin is hit once per tile per run, not once per user.
- **Time dimension:** every response carries `generated_at` and `valid_at`; forecasts are keyed by valid time, so "now" is just the first valid slice.

## 4. Caching and staleness budget
- Each data class has a stated freshness budget: current conditions 10 min, hourly forecast 1 h, daily 6 h, severe alerts 1 min, radar 5 min. Cache TTLs are set from that budget, not guessed.
- Stale-while-revalidate at the CDN: users get the previous run instantly while the new one is fetched in the background. This is why a model run being late never turns into a 500.
- Cache keys include the model run id, so a new run is a cold key rather than an invalidation storm.

## 5. Alerts are the latency-critical path
- Severe-weather alerts come from a separate, push-based feed. Ingest, deduplicate by `(region, event, valid_from)`, then fan out through a geospatial index (S2/geohash cells) so "alerts near me" is a cell lookup, not a polygon scan.
- Notifications go through a queue with per-user dedupe and quiet hours; the app's in-app alert banner reads the same store.

## 6. Failure and the interesting trade-off
- If an upstream provider is down: serve the last good run and mark it stale rather than error. If two providers cover the same region, blend or fail over by quality score.
- The trade-off to name: **grid resolution vs cost**. Doubling resolution quadruples tiles and storage. Most consumer queries do not need it, so store coarse globally and refine only where a paying tier or radar overlay demands it.

Full breakdown in the repo: `system-design-weather-service.md`.

**The 12:00 model run is 40 minutes late and a hurricane alert just fired. What does the user see, and which timestamp in the design decides it?**
