# Design web analytics (pageviews and unique visitors) for a busy site: the system design interview breakdown

**The prompt:** "A site gets 50,000 requests a second at peak. The product team wants pageviews, unique visitors, top pages, referrers and a live 'visitors right now' number. Events must not be lost, and the dashboard can be a few minutes behind. Design it."

The trap is not collecting events. It is counting *unique* things at scale without a database falling over, and being honest about sampling.

## 1. Clarify in one breath
- Write-heavy, read-light: every pageview is an event; dashboards read aggregates, not raw rows.
- Unique visitors "per day" need a memory-bounded counting structure — you cannot keep a set of 40 million user ids per page.
- Freshness: real-time count within seconds for "online now", everything else within minutes or hours.
- Correctness target: "within about 1%, never double-count a retried beacon."

## 2. Collection
- **A tiny JS beacon** on the page sends a POST when the page becomes visible (`visibilitychange`, not just `load`). One request per pageview, sent with `navigator.sendBeacon` so it survives navigation.
- **The event:** `site_id, path, referrer, user_id or anonymous_id, session_id, ts, viewport, country (from edge), utm params`. `site_id` is the tenant.
- **Anonymous identity** is a first-party cookie with a random `visitor_id` plus a daily-rotating salt so "unique today" can't be stitched across days forever. No third-party cookie needed.
- **Edge collector** is a stateless HTTP service in front of a queue (Kafka or Kinesis), partitioned by `site_id` so one site's traffic spike cannot starve another's ordering. It validates, attaches server time and geo, and returns 204 fast.

## 3. The pipeline
- Collector → **message queue** → **stream processor** (Flink or Kafka Streams) → **rollups** in two sinks: a time-series/OLAP store (ClickHouse, BigQuery, Druid) for queries and a Redis for realtime counters.
- **Idempotency:** each event carries an `event_id` (uuid from the beacon). Stream processor dedupes on `(site_id, event_id)` within a sliding window — a retried beacon after a network blip is counted once. At-least-once delivery from the queue becomes effectively-once counting.
- **Batching into columnar storage:** the processor writes minute-level rollups, not raw events one by one. Raw events land in object storage partitioned by `site_id/date/hour` for backfill and ad-hoc analysis.

## 4. Counting uniques without blowing up
- **Exact is expensive.** Per-site per-day unique visitors on a busy site is millions of ids. Keeping sets in Redis is possible for small sites — for the big ones it is tens of GB a day.
- **Use a HyperLogLog sketch** (in Redis `PFADD`/`PFCOUNT`, or in the stream job). HLL gives ~0.8% error with 12 KB per sketch; union across pages is free. State the error budget explicitly — that is the mature answer.
- **Unique visitors per day** = HLL per site per day (and per path for top pages). Roll up hourly, union at day end.
- **Sessions** are 30-minute inactivity buckets per `visitor_id`: a session id is minted client-side on first event, or server-side by the processor counting a gap >30 min. Then "bounce rate" is a session with one pageview — say what your definition is.
- **"Online right now"** is a Redis key per visitor with a TTL of 5 minutes (`SETEX online:{site}:{visitor} 300 1`), counted with `SCARD` of a sorted set scored by last-seen time. It's approximate and windowed — that's fine, it's a live widget.

## 5. Serving queries
- **Dashboards query rollups only** (minute → hour → day → month), never raw events. Aggregate-on-write in the stream job is what keeps queries cheap.
- **Pre-aggregate the top N pages per site per hour** plus an "other" bucket; a long-tail query hits the OLAP store directly.
- **Realtime tile** reads Redis; it is clearly labelled as such and allowed to be 10-60 s stale.
- **Backfill / correctness job** recomputes the day from raw object-storage events at 03:00 and corrects the rollups. Small discrepancies from late-arriving events (a beacon that arrived after the hour closed) are handled by watermarking — hold the window open a few minutes.

## 6. Follow-ups to be ready for
- *"How do you stop bot traffic?"* — A filter in the collector (known bot user agents, no-referrer headless), plus an allowlist of `site_id` domains and signed beacon tokens minted per page load so scripts cannot inflate views.
- *"Single-page apps?"* — The beacon fires on route change, not only load; the SDK listens to the history API.
- *"How do you handle a traffic spike — a viral post?"* — The collector is stateless behind a load balancer; Kafka absorbs bursts; rollups lag a couple of minutes, which is acceptable. Apply per-site backpressure and a sampling mode that says "sampled 1 in 10" in the response metadata.
- *"Privacy / GDPR?"* — First-party, salted visitor ids, retention policy on raw events (e.g. 90 days raw, aggregates indefinitely), a data-deletion path by visitor id.
- *"Why not just query the logs?"* — You can, for debugging. Logs don't dedupe retries, don't give HLL uniques cheaply, and scanning them per dashboard is slow.

## 7. What to say first
"Stateless collector → Kafka partitioned by site → stream processor that dedupes on event id and writes minute rollups to an OLAP store for dashboards, plus Redis for a realtime online count. Uniques use HyperLogLog per site per day (about 0.8% error, 12 KB a sketch) instead of sets. Dashboards read rollups, never raw events, and a nightly job backfills from raw events stored in object storage."
