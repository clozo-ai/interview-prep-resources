# Design school bus tracking and parent notifications: the system design interview breakdown

**The prompt:** "Design a system that tracks school buses, tells parents when the bus is five minutes away, and records who got on and off."

The interview is about **real-time location at thousands of vehicles**, **ETA that parents trust**, and **a child-safety record that must be auditable**.

## 1. Clarify in one breath
- Actors: driver (tablet/app), parents, school dispatcher, the bus company, the child's RFID card or phone.
- Objects: `route`, `route_stop` (ordered with planned times), `trip` (a run of a route on a date), `vehicle_position`, `boarding_event` (child, stop, trip, direction), `alert`.
- Targets: positions arrive within ~10 seconds; a parent gets a "5 minutes away" push that is reliable, not noisy; a boarding record proves on and off for every child on a trip.

## 2. Location ingest at fleet scale
- Each bus is an edge device: it buffers GPS pings and uploads over cellular. Pings are small and frequent, so send them over a lightweight stream (MQTT or WebSocket) and write to a time-series store partitioned by vehicle and day.
- Positions are lossy and out of order. The trip's current position is the latest ping by device timestamp within a staleness window; a new trip's telemetry must be tagged with a trip id from the driver app so a repositioning deadhead is not shown to parents.
- Downsampling for history (one point per 30s) keeps storage cheap; the live feed stays full resolution.

## 3. ETA that a parent will believe
- ETA is computed from the bus's current position to each upcoming stop along the route polyline, using historical segment travel times by time of day, not free-flow speed. Recompute every ping and only push when the ETA crosses a threshold or changes materially (hysteresis), so parents are not spammed.
- Geofences around stops (a radius with dwell time) trigger the "arriving" and "departed" events; GPS drift is handled by requiring the stop dwell before the departure event fires.

## 4. Boarding records
- A child taps a card on the bus reader. The reader is offline-capable and stores taps locally; they upload on reconnect, keyed by a device-generated id, so a tap is never lost or duplicated.
- Each tap is an `(child_id, trip_id, stop, direction, time, reader_id)`. The trip's roster is built per direction: a child is `on_board` between an inbound tap and an outbound tap (or trip end). Exceptions — an off tap with no on tap, a child expected on this trip with no tap — raise a dispatcher alert and a parent notification.

## 5. Notifications
- Parents subscribe to `(child, stop, direction)` and receive push notifications; multiple parents or guardians can subscribe.
- Delivery is at-least-once with a dedupe key on the event, because a duplicate "bus arrived" message is confusing. A status page for the route covers the case where push delivery fails.

## 6. Privacy and retention
- Child location history is retained for a bounded window (often a term), then only boarding records are kept for the school's records. Photos are never live-streamed to parents by default; if offered, they go through a media pipeline that strips metadata.

**Trade-offs to name:** frequent pings (accurate ETA, battery and data cost) vs coarse (cheap, laggy); automatic alerts on every anomaly (safety) vs dispatcher triage (fewer false alarms); offline reader with server reconciliation (resilient) vs online-only (simpler).

## 7. Follow-up that separates candidates
"A bus is 20 minutes late because of a crash, and parents at stop 4 get an ETA that says 2 minutes for 15 minutes." Answer: ETA uses live traffic-adjusted segment speeds and confidence; when variance is high, show a range and a "delayed" state instead of a hard number, and push updates only on threshold crossings.

Full breakdown in the repo: `system-design-school-bus-tracking.md`.
