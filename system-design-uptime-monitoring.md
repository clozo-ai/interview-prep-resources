# Design an uptime monitoring service: the system design interview breakdown

**The prompt:** "Design a service like Pingdom: customers register URLs, you check them every minute from multiple regions, and you page them when something breaks — without false alarms."

The interview is about **massively parallel scheduled probes**, **deciding what "down" means**, and **notification that is deduplicated and escalated**.

## 1. Clarify in one breath
- Actors: customer (teams, on-call), the probes, notification channels (email, SMS, webhook).
- Objects: `check` (url, method, interval, expected status, regions, timeout), `probe_result`, `incident`, `alert_rule`, `subscription` (who gets paged).
- Targets: detection within ~2 intervals, false-alarm rate near zero, no duplicate pages for the same incident, a probe failure in one region must not page everyone.

## 2. Scheduling probes at scale
- Each check has a `next_run_at`. A scheduler partitions checks by hash of id across workers; workers claim due checks in batches with `SELECT ... WHERE next_run_at <= now() ORDER BY next_run_at LIMIT n FOR UPDATE SKIP LOCKED`, then re-insert `next_run_at = now() + interval`. That gives at-least-once execution without a central lock.
- Probes run in at least 3 regions. A regional prober pulls assignments for its region and writes `probe_result(check_id, region, at, status, latency_ms, error)` to a time-series store or append-only table. Results are fire-and-forget; the scheduler never waits for them.

## 3. What does "down" mean
- A region is failing for a check when N consecutive probes fail (N=2, say). The check is **down** when a quorum of regions agree (>=2 of 3) — a single region's network blip is not a customer outage. This is the central design decision, and it should be stated in the first five minutes.
- Never alert on a single failure. Use a state machine per `(check)` over the aggregated region states: `up -> degraded -> down -> recovering -> up`, with confirmation windows (`down` requires the condition to hold for M consecutive rounds or T seconds).
- Degraded (slow but 200) is a separate state and a separate alert rule; customers want latency alerts that do not fire the downtime page.

## 4. Incidents and notification
- A `down` transition opens or reuses an `incident` keyed by `(check_id, open)`. Alerts are notifications to each subscription with a dedupe key `(incident_id, channel, contact, state)` so retries and multiple workers never page twice.
- Notification delivery is a queue with per-channel rate limits and backoff; SMS and calls go through providers with failover. Escalation policies: page primary, wait 5 minutes unacknowledged, page secondary.
- Acknowledging an incident in the app or via a link suppresses repeats but does not close it; recovery closes it and sends a single "resolved" message with duration.

## 5. Storage and queries
- Probe results are high-volume time series (round-robin or columnar). Keep raw 1-minute points for 30 days, roll up to 5-minute and hourly for the dashboard. The customer-facing uptime percentage is computed from rollups, not raw scans.
- Status pages are a read model: last state per check plus last N incidents, cached and served from CDN with short TTL.

## 6. Checking safely
- Follow redirects up to a limit, enforce a timeout shorter than the interval, cap response body read (a 10MB download every minute is a self-inflicted load test), verify TLS certificates optionally, and support custom headers and basic auth stored encrypted.
- SSRF is real: block private IP ranges unless the customer explicitly opts into internal checks, which run from agents inside their network.

**Trade-offs to name:** push vs pull probes (pull works anywhere, push needs an agent); quorum vs single-region (fewer false pages, slower detection); at-least-once scheduling (simple, duplicates deduped downstream) vs exactly-once timers (complex).

## 7. Follow-up that separates candidates
"A customer's site blocks one region's IPs." Answer: that region's probes fail, the quorum keeps the check up, the dashboard shows the regional breakdown and a "degraded from EU" hint, and no page is sent — unless the customer sets a single-region alert rule on purpose.

Full breakdown in the repo: `system-design-uptime-monitoring.md`.
