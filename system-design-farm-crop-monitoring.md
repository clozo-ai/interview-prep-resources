# Design a farm crop monitoring platform: the system design interview breakdown

**The prompt:** "Farms have soil sensors, weather stations and satellite imagery. Agronomists get alerts when a field is too dry, and farmers see a yield forecast. Design it."

The interview is about **combining a noisy high-volume sensor stream with slow raster data, and turning both into decisions a farmer trusts**.

## 1. Clarify in one breath
- Actors: farmer (fields, alerts, recommendations), agronomist (rules, advisories), field sensors (soil moisture, temperature, rain gauge), weather provider (forecast API), satellite imagery provider (multi-band rasters every few days), machinery (sprayer logs, yield monitor).
- Objects: `farm` -> `field` (polygon, crop, planting date), `device` (sensor, field, position), `reading` (device, timestamp, value), `raster scene` (satellite tile, field, date, index like NDVI), `alert` (field, rule, window, state), `yield estimate` (field, date, number).
- Targets: alert when a field's soil moisture stays below threshold for a window, not on one bad reading; forecasts refresh daily; sensor data arrives with gaps and bad values and must not trigger nonsense.

## 2. Fields are polygons, not points
- The fundamental object is a geographic polygon (the field boundary). Sensors sit at points inside it; satellite rasters cover it with pixels. A field-scoped query is "all readings inside this polygon" and "average NDVI over the pixels that intersect this polygon".
- Store boundaries as geo polygons in PostGIS; points carry a field id for fast lookups. Raster crops per field, computed once when a scene arrives, give you a small table of per-field index values instead of querying huge rasters at request time.
- Spatial joins are done at ingest, not in the dashboard: when a reading arrives with a device id, the field id is already known; when a scene arrives, a batch job intersects it with all fields and writes per-field index values.

## 3. Noisy sensors and missing data
- A sensor reading is a value with a timestamp that may be late, duplicated or bogus (drifts, spikes). Validate against physical ranges and against neighbours: a moisture spike of 40% in one minute is dropped and flagged.
- Gap handling: readings are expected every 15 minutes; a gap is a device ticket, and the field-level series is resampled into hourly buckets using the last valid value only within a bounded window. Never fill days of gaps with stale values silently.
- Because alerts are about trends over days, the pipeline computes a rolling window (say 24h mean) per field rather than evaluating thresholds on individual readings. That single decision kills most false alarms.

## 4. Alert rules as data
- A rule is (field or crop type, metric, operator, window, threshold, cooldown, severity): "soil moisture 24h mean below 25% for 12h -> irrigation alert, no repeat within 48h". Rules are evaluated by a scheduler over the hourly field series, not by each incoming reading.
- Cooldown and dedupe per (field, rule, window) prevent alert storms; the alert has a state (`firing`, `acknowledged`, `resolved`) and resolves when the metric returns to normal.
- Alerts go out via push, SMS or app with a plain-language sentence and the action ("field 3 has been dry for 12 hours; it is forecast to rain tomorrow evening"). Farmers trust alerts that explain why.

## 5. Satellite and weather are batch jobs on a schedule
- Imagery arrives as tiles for a scene date. The pipeline filters clouds (a quality band), clips to field polygons and stores per-field index values per scene date. Before clouds, fields appear missing - the UI shows the last clear date, not a fake zero.
- Weather is an external forecast API per field (or per grid cell nearest the field), fetched daily and cached; forecasts are predictions, shown with a date and a confidence band, never mixed with measured values without labelling.
- Yield forecast is a model (crop, planting date, cumulative rainfall, NDVI history, soil type) trained on historical fields; in an interview, describe the features and the evaluation (MAE by field, hold-out seasons), and keep it a batch job because a forecast per field per day is fine.

## 6. Multi-tenant access and offline field work
- Farms belong to accounts; an agronomist can be a consultant to several farms. Permissions are role-based per farm, and every query is scoped by farm id (row-level filtered or partitioned).
- Farmers work in fields with no signal: the mobile app caches the fields, the last alerts and the map tiles; actions taken offline (acknowledging an alert, recording a spray) sync back with client ids when the phone reconnects.
- Device onboarding: a sensor is claimed by a farmer by QR code and linked to a field; the association is versioned so moving a sensor to a new field does not rewrite history - readings keep the field they were taken in.

## 7. What the interview is really checking
- Field as polygon with spatial joins at ingest and per-field crops of rasters, not dashboard-time heavy queries.
- Sensor validation, gap handling and rolling-window rule evaluation with cooldowns and alert state.
- Alert wording with reason and recommended action, dedupe and resolve.
- Satellite and weather as scheduled batch inputs with explicit cloud and prediction caveats.
- Multi-tenant scoping, offline app sync, versioned device-to-field association.

**Trade-offs to name:** per-field raster crops (cheap queries, storage for per-field values) vs querying raw tiles (no extra storage, slow); evaluate rules on arrival (fresh) vs hourly over a rolling series (less noise, up to an hour late); alerts via SMS (reaches everyone, cost) vs push only (free, may be missed); model forecast per field (specific, data-hungry) vs per region (simpler, less useful).

## 8. Follow-up that separates candidates
"A rain sensor reads 400 mm in one minute during a storm, and the same day two neighbour sensors read 12 mm and 8 mm. What does the pipeline do, and what does the farmer see?" Answer: the range check and the neighbour comparison both flag the reading as an outlier before it reaches the field series; the hour's rainfall comes from the median of valid readings, the bad device gets a maintenance ticket, and the farmer's alert says rain was measured - with no irrigation-alert suppression based on a bogus 400 mm.

## 9. The 60-second summary
Fields are polygons; readings and raster scenes are spatially joined to fields at ingest, with per-field index values cropped from satellite scenes. Sensors are validated against ranges and neighbours, gaps are marked, and rules evaluate rolling windows with cooldowns and alert states, each alert carrying a reason and an action. Weather and imagery are scheduled batch inputs with cloud and forecast labels; a batch yield model per field is evaluated by MAE; everything is farm-scoped with offline app sync and versioned sensor-to-field links.
