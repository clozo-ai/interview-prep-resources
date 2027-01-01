# Design an ad click aggregation system: the system design interview breakdown

**The prompt:** "Every ad click has to be counted so advertisers can see spend and clicks within a minute. Design it."

The trap is saying "Kafka plus a counter". The interviewer is testing two things: **deduplication** (the same click arrives twice) and **late events** (a phone that was offline for two hours finally sends its batch).

## 1. Clarify in one breath
- Scale: 1M clicks/sec peak, 10k advertisers, 500k active ads.
- Latency: dashboards within 60s is fine. Billing must be exact — but billing can run daily.
- Correctness: clicks are money, so no double counting; a click 3 hours late must still land on the right day.
- Query shape: "clicks and spend per campaign per hour" and "per ad per day". Almost never raw rows.

## 2. Write path
1. Click event → gateway validates and stamps `click_id` (UUID), `ad_id`, `campaign_id`, `ts_event`, `ts_ingest`.
2. Push to a log (Kafka) partitioned by `ad_id`, retention 3 days, 3x replication.
3. Consumer micro-batches: aggregate 1-second windows in memory, flush every second to a **pre-aggregated store** keyed by `(ad_id, hour)` with a count and a spend delta.
4. Store partial aggregates in an OLAP-style table (ClickHouse / Druid / BigQuery) rather than a row per click, unless raw events are needed for fraud review.

## 3. Deduplication — the heart of it
- Clicks can be retried by the browser or replays by the consumer, so the pipeline must be **idempotent**.
- Consumer keeps a short-lived seen-set of `click_id` (a Bloom filter or Redis SET with a 10-minute TTL is enough for pipeline retries).
- For end-to-end duplicates (the same click sent twice by the client), the `click_id` is generated on the click and written with the event; a **unique constraint on `(click_id, hour_bucket)`** at the aggregate sink or a compacted topic keyed by `click_id` handles it.
- Distinguish "at-least-once delivery" (fine, dedupe by `click_id`) from "exactly-once" (only true inside one system; state the boundary).

## 4. Late events — the second half of the answer
- Use **event time** for bucketing, **ingest time** only for debugging.
- Watermark: accept events up to, say, 2 hours late into the "live" result. Anything later goes into a **correction batch** that re-aggregates the affected hour and writes a delta to the dashboard and to billing.
- Never mutate the raw bucket in place in a way you can't replay; keep the log as the source of truth so a bad deploy is fixed by re-running the consumer over the last 3 days.
- Dashboards show "live" (with watermark) and "finalised" (24h later). Advertisers understand that; they don't forgive silent double-counting.

## 5. Spend, feedback loops, fraud
- **Spend** updates the campaign budget: an atomic counter per campaign with a periodic flush to the database, and a fast `budget_remaining` check at serve time. Overspend by a few percent is normal; say how you cap it (budget check every second from a local cache).
- **Fraud**: per-IP / per-device rate limits, impossible-velocity rules (more than N clicks/sec from one `click_id` family), and a "suspicious" flag that excludes the click from billing but keeps it in analytics.
- **Hot ads** (a campaign going viral) make one partition hot. Salt the key: `(ad_id, random(0..9))` and sum the 10 sub-aggregates at read time.

## 6. Follow-ups you should expect
- *"How do you answer 'clicks per campaign per hour for last 7 days' fast?"* Pre-aggregated hourly table with campaign index; 7 days × 24 rows per campaign is tiny.
- *"A consumer restarts mid-batch — what happens?"* Offsets committed after the flush; the replay re-sends up to a second of events, which the `click_id` dedupe absorbs.
- *"Can you guarantee a click is counted exactly once ever?"* No. You can guarantee it is not counted twice in the aggregate you bill from.
- *"How do you backfill after a bug?"* Replay the log from the offset, write to a new table, swap.

The answer that lands names the log, the pre-aggregate, the `click_id` dedupe, the watermark plus correction batch, and the budget counter.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=ad-click-aggregation)*
