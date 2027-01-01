# Design a distributed cache: the system design interview breakdown

A distributed cache is the follow-up interviewers reach for after you say "add a cache". The question is not "what is Redis"; it is "what happens when the cache is many machines, and one of them dies?". Here is the answer in the order an interviewer expects it.

## 1. Clarify the job

- **Read-heavy?** A cache only pays if reads outnumber writes by a wide margin.
- **Keys and values:** how big is a value (a row, a rendered page, a serialized object)? This decides whether one machine is enough.
- **Consistency:** is a stale read for 200 ms acceptable (a feed), or must a write be visible immediately (an account balance)?
- **Hit-rate target:** ask for it explicitly. 95% and 99% lead to different designs.

## 2. The first sentence that earns points

Say out loud: "The cache is a hash ring over N nodes, each key belongs to one primary and R replicas, and clients route by consistent hashing so adding a node moves only a slice of keys." That one sentence covers partitioning and why you are not using `hash(key) % N`.

## 3. Partitioning and replication

- **Consistent hashing** with virtual nodes (100-200 per physical node) so load is even and node removal moves ~1/N of keys.
- **Replication factor 2-3**: writes go to the primary, then replicate asynchronously. Reads can go to the primary (strong) or nearest replica (weak).
- **Hot keys** break any hash ring. Mention a local in-process cache in front of the ring for keys above a request threshold, or key salting with a small random suffix for counters.

## 4. What the client library does on a miss

1. Look in the local cache (if any).
2. Ask the ring for the primary; if it times out, try the next node (a hinted handoff or a read from a replica).
3. On miss: load from the database, then write to the cache.
4. **Stampede protection**: a per-key lock or a short single-flight so 5,000 concurrent misses do not become 5,000 database queries. The cheap version is `SET key value NX EX 30` and the losers retry after a short sleep.

## 5. Invalidation: the hard part

- **Write-through**: update the cache inside the write path. Simple, consistent, slower writes.
- **Write-behind**: write cache and queue the database write. Fast, and you now own durability problems.
- **TTL + lazy invalidation**: every key expires; on write you delete the key rather than update it. Delete-not-update avoids the classic race where two writers interleave and leave a stale value flavour in the cache.
- Say which one you picked and why, out loud.

## 6. Failure modes to name unprompted

- **Node death**: replicas take over; the ring rebalances; the first minute after is where latency spikes - circuit-break to the database instead of hammering it.
- **Cache poisoning / bad deploy**: add a key-prefix version so a new release reads a fresh namespace and the old one expires.
- **Network partition**: pick a side. Do you serve stale reads or fall back to the database? State the choice per use case.
- **Eviction**: LRU by default; LFU with a TTL floor for scan-resistance; say that memory is a budget and eviction is the policy that enforces it.

## 7. Numbers to carry in

A 1 ms cache hit versus a 10-20 ms database read; 10k+ ops per second per node; a 95% hit rate turning 20,000 database reads/second into 1,000. Keep them rounded and say "roughly".

## 8. Trade-offs to close with

The cache is a second source of truth you did not ask for. Say that you prefer delete-on-write + TTL, that you accept brief staleness for read scale, and that the fallback path must be tested - a cache outage should slow the site, not take it down.

Follow-ups to expect: "make it multi-region" (per-region caches, write invalidation over a pub/sub channel), "how do you expire 10 million keys a second" (sampled expiry: check 20 random keys per request, or a wheel of TTL buckets), and "how do you know it works" (hit rate, p99 latency, fallback rate).

Practise this one out loud with a timer. If you want to check your answer against the follow-ups an interviewer actually asks, the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the breakdowns, and Interview Clozo is the real-time AI interview copilot for Mac and Windows that maintains this repository.
