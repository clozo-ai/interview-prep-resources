# Design IoT telemetry ingestion: the system design interview breakdown

**The prompt:** "A million sensors send a reading every few seconds. Design the system that receives them, stores them, and shows a dashboard of current and historical values."

The shape is a **firehose**: many small writes from unreliable devices, plus a handful of dashboards. The interviewer wants to see you separate ingestion, storage and query, and to think about the devices that are not reliable.

## 1. Clarify in one breath
- 1M devices × a reading every 5 s ≈ 200k writes/sec of tiny payloads (a few fields, a device id, a timestamp). Bursts on reconnect are the real problem.
- Dashboards: "current value per device" (fast, small) and "this device's last 24 hours" (range scan) and a fleet rollup ("average temperature by site"). Reads are far fewer than writes.
- Devices have flaky connectivity: they buffer locally and may upload minutes of readings in one batch, with the readings' original timestamps.

## 2. Ingestion
- Devices speak a lightweight protocol (MQTT or HTTPS) to a front line of stateless gateways that do nothing but authenticate the device, validate payload shape, and hand off to a durable log (Kafka). Keep the gateway dumb: no database writes on the hot path.
- **Batch by device:** one request can carry many readings; the gateway expands them into events with event time. This absorbs the reconnect storm.
- Back-pressure: if the log is slow, the gateway returns 429/slow-down so devices retry with jitter. Devices buffer while offline and resend — so the pipeline must be **idempotent**.

## 3. Idempotency and ordering
- Each reading has `(device_id, seq)` or a device-generated timestamp; the sink deduplicates on `(device_id, timestamp)` or a per-device sequence number. Retries then cost nothing extra.
- Out-of-order is normal: a device that was offline uploads old readings after new ones. Storage is keyed by event time, so late writes are fine; "current value" is "latest event time", not "last received".
- Monotonic device clocks can drift; keep the gateway receive time alongside the device time, so you can detect a device whose clock is hours off.

## 4. Storage
- Time-series store, partitioned by `(device_id, time bucket)` — a wide-column or purpose-built TSDB (Timescale, InfluxDB, ClickHouse). One row per reading is fine if it is columnar and partitioned; the write path must be append-only.
- **Downsampling** is the key decision: keep raw readings for 7 days, 1-minute averages for 90 days, 1-hour averages for years. The dashboard "last 24h" reads raw or 1-min; the "last year" chart reads hourly. Say the retention tiers out loud.
- "Current value per device" is a separate small key-value table (Redis / DynamoDB) updated on write — so the live dashboard does not scan history.
- Fleet rollups (average per site) come from a stream job, not from querying every device on every dashboard refresh.

## 5. Query side
- Fixed dashboard queries are served from pre-computed rollups; ad-hoc queries scan the columnar store over a bounded time range.
- Cache the dashboard's JSON for a few seconds at the edge; a dashboard that refreshes every 10 s should hit cache for most of its panels.
- Alerts (threshold exceeded) run on the stream, not by polling the database: a stream job evaluates each reading against the device's threshold and emits an alert event.

## 6. Follow-ups you should expect
- *"Ten thousand devices come back online after an outage — what happens?"* Batched uploads, gateway 429 with jitter, log absorbs the burst; the sink is idempotent so duplicates from the retry storm are harmless.
- *"How do you find the last good reading before a device went silent?"* Per-device index on event time; a silence detector is a windowed stream job that fires "no reading in N minutes".
- *"Decimating to hourly without losing a spike."* Downsample with min/max/avg/sum in each bucket, not just the average, so a one-off spike is still visible in the chart.
- *"How do you stop one buggy device flooding the log?"* Per-device rate limit at the gateway (token bucket), and a cap on batch size.
- *"How is per-device data secured?"* Device certificate at the gateway; tenant id attached to the event and enforced in every query.

## 7. What good sounds like
"Stateless gateways authenticate the device and push expanded readings to a partitioned log; the sink deduplicates on (device, seq) and writes to a columnar store keyed by event time with retention tiers; a small key-value table holds the current value per device; rollups and alerts run on the stream; and dashboards read pre-computed aggregates with a short cache."
