# Design click analytics for a URL shortener: the system design interview breakdown

**The prompt:** "You run a URL shortener. Every redirect is a click. Design the analytics so a customer can see clicks per link by day, country and referrer — without slowing the redirect."

This is really a **write-heavy, read-rarely** question. The redirect is on the critical path (a person is waiting in a browser); the analytics is not. The whole answer follows from that one sentence.

## 1. Clarify in one breath
- Redirect latency budget: under 50 ms at p99, worldwide. Analytics can be delayed seconds to a minute.
- Clicks are ~1000x the volume of links, and reads of the dashboard are tiny compared to writes.
- Accept **at-least-once** counting: a duplicated click on a bad retry is far better than a dropped redirect. Say that out loud, because it lets you move the write off the critical path.

## 2. Keep the redirect path clean
- On redirect: look up the target URL (cache in front of the link store), return a 302, and **fire-and-forget an event** — push the click record onto an in-memory queue (or the local Kafka producer buffer) and do not wait for it to be acknowledged.
- If the queue is full or the producer errors, **drop the analytics event**, never the redirect. A lost click is a rounding error; a slow redirect is an outage.
- Do the user-visible work only: resolve short code → long URL, log `(short_code, timestamp, ip_country, referrer, user_agent)`. No joins, no counting at request time.

## 3. The pipeline
- Events land in a durable log (Kafka, Kinesis) partitioned by `short_code` so all clicks for one link are ordered and can be aggregated by one consumer.
- A stream job rolls events up into **pre-aggregated counters**: per link, per minute, per dimension (country, referrer, device). Write the rollup to a column store (ClickHouse, BigQuery, Druid) — good at scanning a few columns over many rows.
- Dashboard queries read the rollups, never raw events. A "last 30 days" query reads 30 rows per dimension instead of millions of raw clicks.
- Raw events go to object storage (parquet) for the long tail: "show me every click from this referrer last March".

## 4. Unique clicks vs total clicks
- "Unique visitors per day" is the classic trap: a naive `COUNT(DISTINCT ip)` over raw events is expensive and wrong behind corporate NAT.
- Cheaper and honest: a **HyperLogLog sketch** per link per day (counts uniques to ~1% error in fixed memory), or a card-counting/hash set for small links. State the error bound; product people accept it once they know.
- Bot filtering: drop known crawler user agents and obvious referrer spoofs at ingest. Keep a flag on the event rather than discarding it, so you can recount later.

## 5. Late and duplicate events
- Mobile browsers and offline buffers can report clicks hours late. The aggregator is keyed by **event time**, not arrival time, and uses a watermark (accept events up to N minutes late; re-open the closed window if something arrives later).
- Duplicates: give each event an id and let the sink be idempotent (upsert by `(event_id)` or accept the small overcount if the flow is at-least-once). Say which you chose and why.

## 6. Follow-ups you should expect
- *"A link goes viral — 100k clicks/sec."* Partition by `short_code`; hot keys are the norm for a popular link, so add a two-level aggregation (local pre-aggregate per consumer, then merge) so one partition does not become the bottleneck.
- *"How do you count clicks by country without GeoIP on the hot path?"* Resolve country at ingest in the stream job from the IP, using a local GeoIP database — never a network lookup on redirect.
- *"Show real-time clicks in the last 5 minutes."* A fast path: a 1-minute tumbling counter in Redis (INCR per link per minute) alongside the batch path. Two paths, two accuracy claims — say both.
- *"How do you keep the dashboard fresh without re-scanning?"* Materialised rollups refreshed on a schedule plus a live counter for the current minute.
- *"How do you bill per click?"* Use the same rollups but reconcile against the raw log monthly; billing needs exactly-once, analytics does not.

## 7. What good sounds like
"The redirect never waits for analytics; events are fire-and-forget into a partitioned log; the stream job pre-aggregates per link and dimension into a column store; uniques are HyperLogLog sketches with a stated error bound; late events are handled by event time and watermarks; and the dashboard reads rollups, not raw clicks."
