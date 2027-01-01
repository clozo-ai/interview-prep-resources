# Design a geospatial index: the system design interview breakdown

**The prompt:** "Design 'find nearby drivers' for a ride-hailing app. 100,000 drivers online in a city, a rider opens the app, and the app must show the nearest 10 in under 200ms."

The shape is **a moving-point index with high write volume and a bounded read radius**. The interview is about why a normal index does not work and which grid you choose.

## 1. Clarify in one breath
- Writes: every driver sends a location update every 3-5 seconds -> ~20-30k writes/second per large city. Reads: ~1 rider request per second per 100 drivers.
- Query: "find the K nearest available drivers within radius R" and filter by availability and vehicle type.
- Accuracy: a slightly stale position (a few seconds) is fine; a missing driver is not. "Nearest" can be approximate within a small margin.
- Drivers move, so the data structure must support deletes/moves cheaply.

## 2. Why not a B-tree on lat/lng
- A composite index on `(lat, lng)` answers "same latitude then sorted longitude" - a rectangle query still reads every driver in the latitude band and filters longitude in memory, and a range on two columns is two range scans joined badly.
- What you need is a **spatial index: a grid or a tree that prunes space**. Say "geohash or quadtree" and explain the tradeoff instead of drawing one.

## 3. Geohash cells in a sorted store - the path most people build
- Encode `(lat, lng)` to a geohash string; shorter prefixes are bigger cells. Store the driver's current position in a per-cell bucket keyed by geohash prefix (e.g., **Redis**: `geo` or a sorted set per cell; or an in-memory map rebuilt from a log).
- A query computes the rider's cell, then the cell plus its 8 neighbours (a 3x3 block), looks up drivers in each, and ranks by real distance. If fewer than K results or the radius is not covered, widen one zoom level and repeat.
- The neighbour lookup matters: a cell boundary can put the nearest driver in the next cell over. Candidates from the 3x3 block, exact haversine distance to filter - that is the two-step pattern: **coarse filter on the grid, exact rank on the candidates**.
- Cell size choice: city radius / zoom. For 200m cells, a cell holds tens of drivers; too fine and you have too many empty cells to scan, too coarse and each query scans thousands.

## 4. Updates: driver position is a heartbeat, not a row update
- Driver app sends location every 4 seconds; the ingest service writes `(driver_id, cell, lat, lng, ts, status)` to an in-memory store with a TTL of ~10 seconds. If a driver goes silent, the entry expires and they disappear from the map - no separate "offline" event needed.
- Do not update a relational row per heartbeat; at 30k/s that is write amplification you do not need. In-memory geo store, optional periodic snapshot to disk for recovery.
- Partition the store by city/region so one city's spike does not touch another. The rider's query hits the partition for their city.

## 5. Ranking and business filters
- After candidates: filter availability and vehicle type, sort by ETA (distance / average speed on the road network) if you have it, else distance. Top K returned with a small random jitter so not every rider sees the same first driver.
- Cache nothing per rider: the query is cheap (one 3x3 lookup + a few dozen distance computations); caching a stale list is worse than recomputing.

## 6. Follow-ups you should expect
- *"What if the driver is in a different cell than the rider expects?"* The 3x3 neighbourhood covers boundaries; the widening loop covers sparse suburbs. Explain the loop termination (max zoom or max radius).
- *"Hot cell - downtown at rush hour."* Shard the cell by hash of driver id into sub-buckets, or use a finer cell for dense areas (a quadtree subdivides only where needed - that is its advantage over a fixed geohash grid).
- *"How do you handle 100x reads during a stadium event?"* Replicate the in-memory store per region; queries are read-only; the riders' requests are served by local replicas and do not touch the write path.
- *"Does the grid have to be exact?"* No - say the accuracy budget: approximate nearest within 50m is acceptable; the exact distance is computed only for the top ~50 candidates.
- *"What about historical routes?"* Different problem: append positions to a time-series store (per driver, time-ordered) for replay; the live index is a TTL cache.

## 7. What good sounds like
"Positions live in an in-memory grid keyed by geohash or quadtree cell, with a 10-second TTL per driver so silence means offline. A query looks at the rider's cell and its 8 neighbours, ranks candidates by exact distance (or ETA), and widens the cell if it finds fewer than K. Writes are heartbeats into the cell bucket, partitioned by city; the grid is the coarse filter and haversine is the exact one. Subdivide dense cells with a quadtree, and shard a hot cell by driver id."
