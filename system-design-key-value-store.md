# Design a distributed key-value store: the system design interview breakdown

**The prompt:** "Design a Dynamo-style key-value store: put and get by key, always writable, horizontally scalable, with configurable consistency."

The interview is about **partitioning, replication and conflict resolution — and saying exactly what 'eventually consistent' costs the caller**.

## 1. Clarify in one breath
- Operations: `get(key)`, `put(key, value)`, optional `delete`. Values are small (≤ 1 MB). No range queries unless the interviewer adds them.
- Targets: p99 read < 10 ms in-region; linearisable reads **only when asked** (then use quorum or a leader); a node failure must not block writes; the ring should scale to hundreds of nodes.
- Consistency knob: `N` replicas, `W` write quorum, `R` read quorum; `W + R > N` gives read-your-writes, `W=1, R=1` gives always-writable.

## 2. Partitioning
- Consistent hashing on the key: a hash ring with virtual nodes (each physical node owns ~100 vnode positions) so adding a node moves ~1/N of the keys, not half.
- Replication: the coordinator forwards a write to the **N successor nodes** on the ring (preference list), skipping nodes that are down. Walk the ring clockwise; that is the classic Dynamo design.
- Hot keys: a single key can exceed one node's capacity. Cache in front, or add key-salting for known hot keys (readers must fan out over salted partitions) — name it as a known limitation.

## 3. Replication and conflicts
- N replicas accept writes independently: a partition is always writable. When partitions heal, **vector clocks (or version vectors)** tell whether one version dominates another; concurrent versions are kept as siblings and returned together on read — then the caller (or a read-time merge) resolves them.
- If you cannot ask clients to merge, use **last-write-wins with a timestamp** — simple, but it silently drops writes when clocks skew, so put NTP-bounded skew assumptions in the design and say what data types (counters, sets) need CRDTs instead.
- Read repair: on a `get`, if replicas disagree, return the newest and asynchronously push it to stale replicas; plus a background **anti-entropy** job using Merkle trees per vnode range to find and repair divergence without comparing every key.

## 4. Failure detection and membership
- Gossip-based membership (SWIM): each node pings a few peers, infection spreads state; a node that misses probes is marked down by the coordinator and skipped in its preference list. No central membership server, or it becomes the single point of failure.
- Hinted handoff: when a target replica is down, the coordinator stores the write on a temporary node with a hint ("for node X") and delivers it when X returns. This keeps `W` achievable during a single-node outage; hints expire to bound disk.
- Sloppy quorum: with `W+R > N` but a node down, writes land on the next healthy node — you have consistency only if `R` reads hit the same healthy set; say that explicitly to be honest about the guarantee.

## 5. Storage engine on each node
- LSM tree: write to a WAL and memtable, flush to immutable SSTables, compact in the background; index a sparse key map per SSTable and bloom filters per file so a get does not touch every level.
- Compaction is the main background cost: size-tiered for write-heavy, levelled for read-heavy/space. Deletes are tombstones that survive until the oldest replica's compaction — that is why tombstone GC is the classic "deleted data came back" bug.
- Each node can hold multiple vnodes, and a vnode is just a token range: rebalancing moves a range by streaming SSTables, not by rehashing everything.

## 6. Reads and the coordinator
- A `get` hits the first `R` healthy replicas in the preference list, waits for `R` responses (with a timeout that drops slow replicas), picks the latest version by vector clock, triggers read repair on the rest.
- The client library (not a proxy) should hold the ring and pick the coordinator: no extra hop, and retries can target the specific failing replica. Remember the ring version is cached client-side: a bad cache is a real failure mode, so nodes can push ring updates.

**Trade-offs to name:** quorum consistency vs availability; LWW (cheap, clock-dependent) vs vector clocks (correct, client burden); hinted handoff (availability) vs extra storage and complexity; read repair (fast) vs anti-entropy (complete but slow).

## 7. Follow-up that separates candidates
"A node returns after 2 hours down; it holds stale data and the ring has moved." Answer: its vnode ranges are streamed to it from current owners before it serves traffic; then it rejoins gossip, and a Merkle-tree anti-entropy pass reconciles the rest. It must not accept reads for its ranges until the transfer is complete.

Full breakdown in the repo: `system-design-key-value-store.md`.
