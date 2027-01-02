# Design a time-series database: the system design interview breakdown

**The prompt:** "Design a time-series database for metrics. Clients write 10 million data points per second - each is a metric name, a set of labels, a timestamp and a value - and dashboards query ranges over the last hour to a year."

The interview is about **the write path (append-only data, high cardinality), the storage layout (time blocks, compression, retention), and query reads that must scan much less than they touch**.

## 1. Clarify in one breath
- Actors: writers (agents, apps), readers (dashboards, alert rules), compactor, retentions.
- Objects: `series` (metric + label set, hashed to a series id), `sample` (series id, ts, value), `block` (a time window of data per shard), `index` (labels -> series ids per block), `downsample` (rollups at 1m, 5m, 1h).
- Targets: ingest 10M points/s, durable (WAL), query last hour in <1s, 1-year range with rollups in seconds, retention by age and cardinality limits.

## 2. Data model and the series problem
- A series is identified by metric name + sorted label (key,value) pairs hashed into a `series_id`; the mapping is kept in an index. Writes arrive as (series, ts, value) with timestamps often slightly late (out of order within a bounded window).
- **High cardinality** (labels like user id or request id) is the classic killer: each new label combination creates a series and index entries. Limit with per-tenant series limits, label quotas, and a documented rule that high-cardinality values belong in logs, not labels.
- Timestamps: allow out-of-order writes within a window (e.g., 1h) by keeping an open head block that accepts them and merges on flush; reject or quarantine far-late samples. Deduplicate on (series, ts) last-write-wins.

## 3. Write path: WAL, head block, shards
- Route each series to a shard by hash(series_id) so ingestion scales horizontally; each shard owns its series and writes to a local WAL before acking, then buffers samples in memory grouped by series and time.
- A head block accumulates recent data (say 2 hours) in memory sorted by series then ts; when it fills or ages out, flush it to object storage as an immutable block, alongside an index (per-block inverted index of label -> sorted series id list, plus series id -> label set).
- Compaction merges small blocks into larger time-window blocks (2h -> 12h -> 7d) and drops overlapping duplicates; compaction runs in the background on the object store, like LSM compaction offline. Immutable blocks make reads lock-free and replication a simple "replicate the WAL / upload blocks".

## 4. Storage format and compression
- Within a block, store samples in columnar chunks: series ids (delta+varint), timestamps (delta-of-delta), values (XOR/Gorilla-style float compression). Sorted by series then time, this compresses 10x-20x and lets a query read only the columns it needs.
- Index per block: inverted index label=value -> posting list of series ids (compressed, sorted) so a label filter intersects posting lists before touching samples. Chunk-level stats (min/max ts per series) skip chunks outside the query range.
- Retention: drop whole blocks by age (cheap - delete objects), plus downsampled rollups kept longer (1m for 30d, 5m for 1y) computed during compaction.

## 5. Read path
- A query specifies metric + label matchers + time range + step. Planner: find blocks overlapping the range (from block time metadata), intersect posting lists to get series ids, then read samples per series per block, merging across blocks and the head.
- Pushdown: apply label filters and time bounds at the block level; aggregate at the leaf (per block) and merge partial aggregates (sum/count/min/max are mergeable; quantiles need sketches or exact merge over raw samples - name that).
- Caching: per-block query results or rollup tables serve dashboards that refresh every 30s; alert rule queries hit the recent head + rollups.
- Fan-out: a query across a year touches many blocks across shards; parallelize by block/shard with a limit on scanned series and a timeout; return partial with a "truncated" flag.

## 6. Failures and multi-tenancy
- Shard writer dies: its WAL replays from object storage (or a replicated log), the head block is rebuilt from the WAL on the replacement, and clients retry idempotent writes.
- Query of death (huge range, many series): per-tenant concurrency limits and a max series scanned; kill slow queries; the rollups make the common 1-year dashboard cheap.
- Tenants: label `__tenant` on every series, tenant id in block path, and limits on series/points ingested per tenant.

## 7. What the interview is really checking
- Series identity + index, and why high cardinality is a first-class problem.
- WAL -> head block -> immutable blocks -> compaction/downsampling pipeline.
- Columnar compression and label inverted index for fast filters.
- Mergeable aggregates and sketch-based quantiles; query fan-out and limits.
- Retention by deleting blocks and rollups for long ranges.

**Trade-offs to name:** in-memory head with out-of-order window (fresh queries; more memory) vs tsdb-style LSM with per-series chunks (handles out-of-order; complex); push ingest (writers send) vs pull scrape (Prometheus model: simpler ops; scrape delay); exact quantiles (correct; expensive) vs sketches (fast; approximate); more rollups (fast long-range; storage and staleness); shard by series hash (even load; queries fan out across all shards) vs shard by tenant (tenant isolation; hotspot tenants).

## 8. Follow-up that separates candidates
"A tenant labels every request with `request_id` and cardinality jumps from 100k to 50 million series in an hour; ingest grinds to a halt." Answer: per-tenant series limit rejects new series past the cap with a counter and a "series limit reached" alert; index insertion is batched; the request_id series are still accepted until the cap, then the tenant fixes the label or moves it to logs/traces; the cap keeps other tenants unaffected and the query index bounds intact.

## 9. The 60-second summary
Writes shard by series hash, go to a WAL then an in-memory head that accepts bounded out-of-order samples, and flush as immutable columnar blocks with a label inverted index into object storage; background compaction merges blocks and produces downsampled rollups; queries use block time metadata and posting-list intersection to read only relevant chunks and merge partial aggregates; retention deletes blocks by age; per-tenant series and query limits keep one bad tenant from hurting the rest.
