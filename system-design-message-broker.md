# Design a message broker: the system design interview breakdown

**The prompt:** "Design a distributed message queue like Kafka: producers publish to topics, consumers read in order, and messages survive broker failures."

The interview is about **the log as the core abstraction**, **durability and ordering guarantees**, and **consumer groups that rebalance without losing their place**.

## 1. Clarify in one breath
- Actors: producer, broker, consumer group, coordinator (metadata).
- Objects: `topic`, `partition`, `offset`, `segment`, `consumer group`, `commit offset`.
- Targets: messages persisted before ack, ordering per partition, at-least-once by default with an idempotent option, throughput in the hundreds of MB/s.

## 2. The log, not a queue
- A topic is split into **partitions**, each an append-only log on disk. A message is `(offset, timestamp, key, headers, value)`. Offset is assigned by the partition leader and is monotonically increasing within a partition.
- Any number of consumer groups can read the same log independently because reading is just "give me from offset X" — no deletion on delivery. Retention is by time or size (segment roll + delete), and the retention boundary is the only thing consumers have never seen. This is why replay is possible and why the broker does not need to track per-consumer state except offsets.

## 3. Partitioning and ordering
- The producer picks a partition: hash of key for affinity, or round-robin for spread. Ordering is guaranteed **only within a partition**, so a key that needs ordering (a user id, an order id) must hash to one partition. State this rule; it is the first thing an interviewer probes.
- With more consumers than partitions, extra consumers idle. Partition count is chosen up front or increased carefully (increasing changes key mapping and therefore ordering for keys — a migration concern).

## 4. Durability and replication
- Each partition has a leader and followers (ISR — in-sync replicas). Producers write to the leader with `acks=all`: it appends to its log and waits for the ISR to fetch (replicate) the offset. Committed = written by all in-sync replicas.
- If the leader fails, the controller elects a new leader from the ISR — no committed data lost. Leaders are spread across brokers so one failure does not take a partition's availability at once.
- Segments are immutable files: append sequentially, index by offset and timestamp, fsync or rely on replication for durability. Page cache makes reads of recent data free, and the OS write-behind gives sequential I/O at disk speed.

## 5. Consumers and rebalancing
- A consumer group has one owner per partition. Group state is kept by a coordinator; members heartbeat, and join/leave triggers a rebalance that reassigns partitions.
- Committed offset per `(group, partition)` must be durable and monotonic-ish; committing offset X tells the group "everything below X is processed", so the consumer must process then commit. That gives at-least-once; exactly-once needs either idempotent downstream writes keyed by `(topic, partition, offset)` or a transactional commit of output + offset.
- Cooperative (incremental) rebalancing: only partitions that moved pause, so a deploy does not stop the world — and consumers get an `onPartitionsRevoked` hook to finish flushing before they lose them.

## 6. Idempotent producer and transactions
- Producer includes a producer id and sequence number per partition; the broker rejects duplicates from retries, giving exactly-once delivery into the log per partition. Transactions let one producer write to several partitions atomically and commit consumer offsets together, which is how stream processing gets exactly-once end to end.

## 7. Operations
- Describe topics (partition count, replication factor, retention), lag per consumer group (log end offset minus committed offset), under-replicated partitions, and disk usage. Replication factor 3 with `min.insync.replicas=2` is the standard recipe that survives one broker loss without blocking writes.
- A slow consumer only hurts itself (its lag grows); a slow broker is handled by leader election. Bootstrapping metadata comes from a set of brokers that answer "who leads partition X of topic Y".

**Trade-offs to name:** log with retention (replayable, cheap fan-out) vs traditional queue with per-message ack (simpler semantics, no replay); `acks=all` (durable, slower) vs `acks=1` (fast, can lose on failover); larger partition count (parallelism) vs more small files and rebalance overhead.

## 7. Follow-up that separates candidates
"A consumer processes a message, crashes before committing the offset, and the group rebalances." Answer: the next owner reads the same offset and processes it again — so processing must be idempotent (upsert by `(topic, partition, offset)` or a business key); after the restart the group resumes from the last committed offset and the duplicate is absorbed.

Full breakdown in the repo: `system-design-message-broker.md`.
