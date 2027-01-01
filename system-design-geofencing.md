# Design a geofencing service: the system design interview breakdown

**The prompt:** "Drivers carry an app. When one enters a zone — a warehouse, a customer's street, a restricted area — the system fires an event: start the drop-off timer, notify the dispatcher, log the visit. Design it."

The interview is about **a stream of noisy location updates**, **cheap spatial containment tests**, and **edge-triggered events that do not flap**.

## 1. Clarify in one breath
- Input: GPS pings from the driver app (lat, lng, accuracy, timestamp, driver_id) every 5-30 s, or on significant movement.
- Rules: polygons (or circles) with a name and an action; hundreds of thousands of zones, most of them small.
- Output: enter/exit events with `(driver_id, zone_id, timestamp)`, at-least-once, deduplicated downstream.
- Constraints: pings arrive out of order and with noise; a phone at a warehouse edge can cross a boundary four times in a minute. Nobody wants four alerts.
- Scale: say 100k drivers, a ping every 10 s = 10k pings/s at peak.

## 2. The pipeline: ingest, index, test
- **Ingest**: pings land on a queue (Kafka, partitioned by `driver_id` so one driver's pings stay ordered on one consumer). The app batches pings when offline and uploads on reconnect with original timestamps.
- **Spatial index**: do not test a ping against every zone. Pre-filter with a grid: each zone is registered in the grid cells its bounding box touches (a coarse cell ~1 km, then exact point-in-polygon only for zones in your cell plus the 8 neighbours, to catch zones near a cell edge). In Postgres with PostGIS that is a `GIST` index on `geography(Polygon)`; at very high rates, keep the zone table in memory per consumer and rebuild it on change events.
- **Point-in-polygon**: ray casting on the polygon, with a cheap circle pre-check (`distance(point, centroid) <= radius`). Small polygons get circles; exact polygons only for odd shapes.
- **Accuracy gate**: if the ping says ±80 m and the zone edge is 20 m away, you cannot trust the side. Attach `accuracy_m` and require it under a threshold to count an entry, or shrink the zone by the accuracy when testing entry and grow it by the accuracy when testing exit (hysteresis).

## 3. Edge-triggered, not level-triggered
- The naive version fires "inside" on every ping while the driver sits in the zone for an hour. Store per `(driver_id, zone_id)` the last known state (`inside: true/false`) in a small stateful store (Redis hash or a state topic compacted by key), and emit only on transitions.
- **Debounce exits**: an exit requires the driver to be outside for N consecutive pings or T seconds. Enter is confirmed by one confident ping (you want the arrival fast); exit is confirmed by the debounce (you want it to not flap). Asymmetric on purpose.
- **Out-of-order pings**: keep `last_ping_ts` per driver and drop pings older than what you already processed, or process into a short per-driver reorder buffer (a few seconds of watermark).
- **Idempotency**: event id = `hash(driver_id, zone_id, transition, minute_bucket)`; downstream consumers dedupe on it because the pipeline is at-least-once.

## 4. Zone changes and delivery
- Zones are edited rarely: version the zone table (`zones_version`), publish changes on a config topic, and consumers swap their in-memory index atomically.
- Events go to a topic keyed by `(driver_id, zone_id)`; consumers: the dispatch service (start drop-off timer), a location history writer, and a notifications worker.
- **At-least-once delivery, not exactly-once**: the drop-off timer must be idempotent — "start timer if not started for this visit" — so a duplicate enter is harmless.
- **Late pings from offline phones**: a driver who was offline uploads a batch; process it as historical. Events carry the original timestamp and a `late: true` flag so consumers can back-date instead of firing a live alert at 11pm.

## 5. Failure and cost
- **GPS drift in cities**: pings jump 30-50 m between buildings. Accuracy gate plus exit debounce handles most of it; show the dispatcher the driver's accuracy so a "left the zone" alert can be believed.
- **Zone hot spots**: one warehouse zone gets 20k pings/s. The grid index keeps the per-ping work constant; partitioning by driver spreads the load.
- **Cost**: storing every ping is the bill. Keep raw pings for a few days (or downsample: keep one per minute beyond 24 h), and keep the derived enter/exit events forever — they are the thing anyone queries.

## 6. Follow-ups to be ready for
- *"How do you detect dwell time (inside for 5 minutes)?"* — The enter event starts a timer keyed by `(driver_id, zone_id, visit_id)`; a scheduled check sees whether the state is still `inside` and the exit has not arrived. Dwell is a derived query on the state store, not a new pipeline.
- *"What if the app is killed and never sends an exit?"* — A timeout: if no ping from a driver for T minutes, close all open visits and mark them `closed_by_timeout`, not `exit`.
- *"Circles instead of polygons?"* — Trivially cheaper (distance to centre); most real zones are circles. Say you support both and store the smaller shape.
- *"How do you test it?"* — Replay recorded traces through the pipeline, plus property tests on point-in-polygon (points on edges, self-intersections) and a flapping trace that must produce exactly one enter and one exit.
