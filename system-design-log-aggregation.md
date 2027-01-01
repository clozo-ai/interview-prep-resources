# Design a log aggregation system: the system design interview breakdown

**The prompt:** "Design a system that collects logs from thousands of servers and lets engineers search them within seconds."

Most candidates draw Filebeat → Kafka → Elasticsearch and stop. The interviewer wants the **ingest volume math**, the **index cost trade-off**, and the **query path** for "show me the errors in the last hour" on a petabyte-scale store.

## 1. Clarify in one breath
- Say ~2,000 servers, ~100 log lines/sec per server → ~200k events/sec, each ~500 bytes → ~100MB/sec, ~8TB/day raw.
- Search latency target: last-15-minutes queries in under 5s, older queries in under 30s.
- Logs are append-only, time-ordered, and 90% never read again — so retention tiers matter.
- "Live tail" (follow a service's logs in real time) is a separate, much simpler path.

## 2. The pipeline, stage by stage
1. **Agent** on every host (structured logging to local disk, tails files, adds host/service/env labels). It must buffer to disk when the network blinks — otherwise a 30s hiccup loses logs.
2. **Buffer**: a durable queue (Kafka, partitioned by `service + shard`) absorbs bursts. Partition by service so a noisy service cannot starve the others, and so per-partition ordering holds.
3. **Ingest/parse**: stateless consumers parse JSON, add timestamps, drop DEBUG for healthy services (dynamic sampling), route to hot/warm/cold stores.
4. **Store**: hot index (Elasticsearch/OpenSearch or ClickHouse) for the last 7–14 days, object storage (Parquet, columnar, partitioned by hour/service) for 90+ days.
5. **Query API**: fans out to the hot index for recent ranges, to the lake via an SQL engine for older ranges, merges, and streams results back.

## 3. The cost decision: index everything or scan?
- Full-text inverted index on all fields is fast but expensive (~1.5–2x raw size with replicas). Compression on the lake is ~5–10x.
- **The standard answer**: index `service`, `level`, `host`, `trace_id` as structured columns, and keep the message text scan-able (compressed) with only `level=error` and the last 24h fully indexed. That gives sub-second "errors from checkout in the last hour" without indexing every message.
- Retention tiers: hot 7 days (SSD), warm 30 days (HDD/cheap), cold 1 year (object store). Delete expiry by partition, not by query.

## 4. Queries and the live tail
- Query by service + time range + level first (these hit index/partition pruning), then filter on message.
- **Live tail** does not go through the cold store: the consumer writes a per-service ring buffer in memory (or Redis stream) and the UI tails it. That caps the tail at "last few minutes" but costs nothing on storage.
- Rate-limit heavy queries per user and per query-cost estimate; add a query cache for the dashboards that are re-run every minute by every on-call engineer.

## 5. Failure modes worth naming
- **Poison log line**: a parser that throws on one bad line stalls the partition → catch, count, dead-letter, never crash the consumer.
- **Ingest spike on an incident**: the incident is exactly when log volume doubles — sampling should be dynamic (drop INFO/DEBUG under load, never drop ERROR), and the queue is what saves you.
- **Duplicate delivery**: at-least-once from the queue means duplicates; dedupe on `(host, file, offset)` or on a log id, and document that counts are approximate.
- **Clock skew**: servers disagree on time; store event time and ingest time, and query on ingest time for "what just arrived".

## 6. Follow-ups the interviewer will ask
- *How do you count errors without scanning everything?* Pre-aggregate per-minute counters per service/level in the consumer, write to a metrics store.
- *Trace correlation?* Every request carries a `trace_id` in the log context; index it, then clicking a trace jumps to the trace viewer.
- *Cost went 3x. What do you cut?* DEBUG sampling, shorter hot retention, fewer replicas, move REPEATABLE queries to the lake.
- *Multi-region?* Regional collectors and stores; the query layer is regional too; logs rarely need cross-region consistency.

## 7. The 60-second answer
"Agents buffer to disk, ship to a Kafka topic partitioned by service, stateless consumers parse and tag, then events go to two sinks: a hot index for 7 days keyed on service/level/time, and Parquet on object storage for 90+ days. Queries route by time range — hot index for recent, SQL over the lake for old. Dynamic sampling sheds INFO/DEBUG under load, never ERROR. Live tail is a separate in-memory ring buffer. Dedupe on host+offset, store event and ingest time separately, and cap query cost per user."
