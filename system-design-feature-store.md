# Design a feature store: the system design interview breakdown

**The prompt:** "Design a feature store for a machine-learning platform: the same features must be available for offline training and online serving, and must not leak the future."

This is a systems question with one sharp correctness core: **training/serving skew** and **point-in-time correctness**. If you only talk about storage, you have missed the point.

## 1. Clarify in one breath
- Two access patterns: **offline** — batch jobs scan terabytes of historical features to build training sets; **online** — a model server looks up the latest value for one entity (user, item) in a few milliseconds.
- The same feature definition must produce both. If the training pipeline and the serving pipeline are separate code, they will drift, and the model degrades in production for no visible reason.
- Features are **time series per entity**, not single values: "user's spend in the last 7 days as of 12:00 on 3 March".

## 2. The central idea: feature definitions, not feature tables
- A feature is declared in a **registry**: name, entity key, source, transformation (SQL or a streaming job), freshness, TTL. Versioned.
- From one definition the platform materialises two stores: the **offline store** (parquet/warehouse, partitioned by date) and the **online store** (key-value: Redis, DynamoDB, Cassandra). Both come from the same transform code — that is what kills skew.
- The registry records which model versions used which feature versions, so a prediction can be traced back to the exact definition.

## 3. Point-in-time correctness
- Training example for event at time T must contain **only feature values known at or before T**. Joining raw history on `user_id` alone pulls future data in — the off-by-one that makes offline metrics look great and online results look average.
- Implementation: every offline feature row carries `(entity_id, event_time, value)`; build training sets with a **point-in-time join** (the latest value with `event_time <= label_time`). Most warehouses now have an ASOF join; otherwise a windowed merge.
- Label time, not label ingestion time. Say that distinction — it is the interview's favourite trap.

## 4. Online serving path
- Model server asks for `(entity_id, [feature names])` → a single batched key lookup in the online store; cache hot entities in-process.
- Latency budget: p99 under 10 ms. Store values pre-computed and serialised (protobuf/msgpack), not recomputed at read time. If a feature is expensive, it is computed by a stream or batch job and written, not calculated on demand.
- **Freshness is per feature:** a batch feature updated nightly is fine for "account age"; "items in cart in the last 10 min" needs a stream job. The registry declares expected freshness and the platform alerts when a feature is stale.
- Missing feature: fall back to a documented default and record the miss; do not silently serve null into the model.

## 5. Keeping the stores consistent
- Batch path: scheduled job writes dated partitions to the offline store and upserts the latest value to the online store (idempotent on `(entity_id, feature, event_time)` — never overwrite a newer value with an older one).
- Stream path: events → stream transform → write both offline (for later backfill) and online (immediately), with the same event time.
- Backfills: re-running a feature for last month must land in the offline store only; do not push historical values into the online store or you will overwrite fresh ones.

## 6. Follow-ups you should expect
- *"How do you handle late events?"* Event time drives the key; a late event older than the current online value is written offline and dropped online, or applied only if it is newer.
- *"How do you prevent training-serving skew in a new feature?"* Shadow-compare: log online feature values for a sample of requests and join them against the offline store for the same timestamp — a skew metric on a dashboard.
- *"Scale — billions of entities."* Online store partitioned by entity hash; TTL to expire stale entities; offline store partitioned by date and bucketed by entity so point-in-time joins do not read the whole table.
- *"Feature discovery."* Registry is searchable, with owner, description and usage count; deprecate unused features.
- *"Access control."* Features can carry PII; the registry tags it and the serving API filters by caller.

## 7. What good sounds like
"Features are declared once in a registry and materialised to both an offline and an online store from the same code; offline rows carry event time and training sets use a point-in-time join so nothing leaks; online lookups are pre-computed batched key reads with per-feature freshness alerting; and a skew-monitoring job compares online values against offline history."
