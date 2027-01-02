# Design a fleet telematics platform: the system design interview breakdown

**The prompt:** "Design a system that tracks a delivery fleet of 20,000 vans: live location, utilisation reports, and alerts for speeding and harsh braking."

The interview is about **an ingest firehose from mobile vehicles**, **geofences evaluated at scale**, and **reporting over a time-series lake without scanning it nightly**.

## 1. Clarify in one breath
- Actors: fleet manager, driver, vehicle telematics unit (OBD or hardwired), dispatcher.
- Objects: `vehicle`, `driver` (assignment over time), `trip` (ignition on to off), `position_sample`, `event` (speeding, harsh brake, idling, geofence enter/exit), `geofence`.
- Targets: live map freshness within 10s; the driver-to-vehicle mapping is correct for reports (a shared van has many drivers); alerts delivered within 30s; a year of history queryable for reports.

## 2. Ingest: connection per vehicle, spool on the device
- Vehicles connect over MQTT/WebSocket with client certificates. Each device has a monotonic sample sequence and a store-and-forward buffer for dead zones: when it reconnects it uploads the gap, so the server must accept out-of-order and duplicate samples (dedupe by `(device_id, sequence)`).
- Write the raw stream to a hot time-series store partitioned by `(device_id, day)`, and only then evaluate rules. The consumer group lags behind during a burst of reconnects; the map marks a vehicle stale after N missed samples instead of showing an old position as live.

## 3. Trips and the driver question
- A trip is bounded by ignition on/off events with a gap heuristic (a 5-minute signal loss does not end a trip). The server assigns the driver from the last login/tap or from a schedule roster; ambiguity is a `driver_unassigned` field, never a silent guess, because fuel-card and insurance reports depend on it.
- Fuel and odometer come from the same stream but are noisy; store raw readings and a derived value with a confidence, and reconcile odometer against the manufacturer's service record.

## 4. Rules and geofences
- Speed limits are per road segment, so evaluating "speeding" in the vehicle is the only way to be accurate offline: push a local map of segments with limits to the device, and treat its events as claims to verify against the uploaded trace, not as final truth.
- Geofences (depots, customer sites) are evaluated on the server only for exceptions, or on the device for immediate alerts. Keep the geofence index in memory with an R-tree or grid cell buckets; thousands of fences against 20k vehicles per second needs a spatial index and cell memoisation, not a linear scan.

## 5. Reporting
- Reports ask "utilisation for van X in March" or "idling hours by depot": pre-aggregate hourly rollups per vehicle (distance, engine hours, harsh events, idling) as the stream passes through. The rollup table is the report's source of truth, and raw samples are only for drill-down and disputes.
- Late samples arriving from dead zones must land in the correct hour bucket: rollups are keyed by `(vehicle_id, hour)` and merged idempotently, and a bucket is marked final after a water-mark (e.g. 48 hours).

## 6. Privacy and driver relations
- Driver-level location histories are personal data. Retention windows and role-based access (a manager sees their depot, not the whole fleet) belong in the design, plus a clear policy for off-shift tracking: an ignition-off van must not become an employee tracker.

**Trade-offs to name:** device-side speed rules (offline accuracy) vs server-side (single source of truth); raw retention (drill-down) vs rollups only (cheap); live map via websocket (fresh, connections) vs polling.

## 7. Follow-up that separates candidates
"A van drives through a dead zone for three hours and uploads 4,000 samples; the live map jumps and the day's report is wrong." Answer: the samples land in their own trip and hour buckets, the map only shows the latest in-order sample as live and treats a 3-hour-old sample as history, and the rollups are recalculated idempotently once the water-mark moves.

Full breakdown in the repo: `system-design-fleet-telematics.md`.
