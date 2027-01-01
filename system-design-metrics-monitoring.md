# Design a metrics and monitoring system: the system design interview breakdown

**The prompt:** "Design something like Prometheus + Grafana that ingests metrics from 10,000 hosts."

It's a write-heavy time-series problem. The whole answer is about how you lay out data on disk so 1 million samples a second don't melt it.

## 1. Clarify
- 10k hosts x 500 series = 5M active time series; scrape every 15s -> ~330k samples/sec.
- Writes dominate: reads are dashboards (last 1h-7d) and alerts (every 30s).
- Retention: raw 15 days, downsampled 1 year.
- Eventual consistency is fine; a metric being 30s late is acceptable.

## 2. Data model
A series is `name{labels}` - the label set is the identity. The cardinality answer matters: `host` is fine, `user_id` as a label is how you die. Say it explicitly.

Each point is (timestamp, value). Almost always a float64 plus a varint timestamp.

## 3. Storage - the core of the answer
- **Shard by series hash** (hash of name+labels) across nodes, so one series lives on one node. Each node owns a time window on disk.
- Inside a shard: **time blocks of 2 hours**, one directory per block, one file per series chunk, compressed in columnar form (timestamps delta-of-delta, values XOR-encoded - Gorilla-style). That gets ~1.5 bytes per sample instead of 16.
- **In-memory head block** for the last 2 hours, WAL for crash safety; flush to object storage when full.
- **Inverted index** from label -> series ids, so a query like `http_errors{service="payments"}` resolves without scanning.

## 4. Write path
Scrape -> a stateless ingest tier -> consistent hash to the owning shard -> append to head + WAL. Replication factor 2 for durability.

## 5. Read path and alerts
- Query: resolve labels via the index, pick the overlapping blocks, do a k-way merge by timestamp, apply the function (rate/sum by).
- **Alerting is a separate loop:** evaluate rules every 15-30s against recent data, dedupe, and route. Don't put alerts on the dashboard query path - a slow dashboard should not delay a page.
- **Downsampling:** roll 15s -> 1m -> 1h blocks in a background job; long-range queries read the coarse blocks.

## 6. Trade-offs to name
- Pull (scrape) vs push: pull means the server decides what's alive and gives you `up`; push suits short-lived jobs. Most systems support both.
- Cardinality is the real cost driver - a label with 1M values multiplies every index.
- Lossy compression vs lossless: for monitoring, lossy is fine; for billing, it isn't.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=metrics-monitoring)*
