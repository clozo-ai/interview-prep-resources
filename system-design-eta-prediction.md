# Design an ETA prediction service: the system design interview breakdown

**The prompt:** "When a user requests a ride, estimate how long the driver will take to arrive — accurate to a minute, for a city of millions, refreshed every few seconds."

The trap is a single formula (distance ÷ speed). The interviewer wants **live traffic data, model serving, freshness vs cost**, and honest error handling.

## 1. Clarify in one breath
- Output: ETA in seconds with a confidence band, for pickup (driver → rider) and for the trip itself.
- Inputs: GPS pings from drivers (every 2–5s), road graph, historical speed per road segment per time-of-day, live traffic, weather.
- Freshness: pickup ETA must reflect the last 60s of traffic; trip ETA can be a few minutes stale.
- Scale: 500k active drivers, 2M ETA requests/min at peak; p99 < 200ms.

## 2. The road graph and live speeds
1. Map data is a **graph**: nodes = intersections, edges = road segments with length, speed limit, one-way flag.
2. Partition the graph by **geohash cells** so a query only touches the cells along the route plus neighbours — never load the whole city.
3. **Live speed per edge** is a streaming aggregate: driver pings map to edges → sliding window (e.g. 5 min) → trimmed mean speed per edge. Store in a low-latency store (Redis / in-memory grid) with a TTL.
4. Edges with no live data fall back to the **historical speed table** keyed by (edge_id, hour_of_week), then to speed limit × a congestion factor.

## 3. Routing and prediction — the core of the answer
- Shortest path with **time-dependent weights**: Dijkstra / A* where edge cost = travel time from live+historical speed, not distance.
- For scale, precompute landmarks (ALT) or contraction hierarchies; run the search on the cells the route touches.
- A **model** (gradient-boosted trees or a small neural net) takes features — route length, number of turns, live speed per segment, historical profile, time of day, weather, driver's recent speed — and outputs an ETA with a quantile band (p50, p90).
- **Train offline** on completed trips (predicted vs actual), evaluate by MAE and by calibration (do 10-minute ETAs arrive within 10 minutes 50% of the time?).

## 4. Scale and the parts people forget
- **Refresh cadence:** recompute pickup ETA every 30–60s and push it to the rider app over the existing socket; do not recompute per request from scratch.
- **Congestion bursts:** a spike of pings in one cell is a burst — aggregate in a stream processor with a short window, not per-ping writes.
- **The cold-start problem:** a new city has no historical table; fall back to speed limit and learn from the first weeks' trips.
- **Feedback loop:** if ETAs drive dispatch, they change the traffic they measure — log the prediction at request time so evaluation is not biased.
- **Caching:** cache ETA per (origin cell, dest cell, 1-minute bucket); invalidate on a traffic event in that cell.

## 5. Follow-ups you should expect
- *"Driver app goes offline mid-trip?"* Interpolate from last known position along the route; widen the confidence band.
- *"How do you validate the model in production?"* Shadow mode on a slice of requests, compare predicted vs actual per bucket, alert when calibration drifts.
- *"What about events — concerts, accidents?"* A manual/auto incident feed overrides the edge speed for the affected cell for a TTL.
- *"How do you keep the map and the traffic store consistent?"* Map updates are versioned; traffic keys are edge ids that are stable across versions.

The answer that lands: a cell-partitioned road graph, live edge speeds with historical fallback, a calibrated model with a confidence band, and a refresh loop that pushes rather than polls.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=eta)*
