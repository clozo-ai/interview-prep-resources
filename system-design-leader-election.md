# Design leader election: the system design interview breakdown

**The prompt:** "Design leader election for a cluster of nodes. Many services need exactly one active node at a time - a cron runner, a partition consumer, a cache warmer. When the leader dies, another node takes over within seconds without two leaders acting at once."

The interview is about **exactly-one semantics under failure: leases, fencing tokens, and what happens to a leader that is alive but unreachable**.

## 1. Clarify in one breath
- Actors: candidate nodes, the election coordination store (etcd/ZooKeeper/Consul, or your own), the services that need a leader.
- Objects: `election` (name), `term` (epoch number, monotonic), `lease` (TTL, owner), `fencing token` (term), `watch` (on leadership change).
- Targets: failover in a few seconds; never two nodes acting as leader at the same time (or if briefly, actions must be safe via fencing); clients know who the leader is.

## 2. The primitive: a lease plus a term
- Leadership is a **lease** in a linearizable store: node creates or renews a key `election/{name}/leader` with a TTL and its node id, using CAS or a transaction that fails if the key exists and is not expired. Whoever holds it is leader for that term.
- Each new leadership gets a **term number** that strictly increases (stored in the store). The term is the fencing token: every write the leader makes to shared state includes the term, and the downstream resource rejects a write with a term lower than the highest it has seen. That is how you prevent an old, paused leader from writing after the new one took over - TTL expiry alone (a "zombie leader" that does not know it lost) is a famous bug.
- The store's own expiry is driven by its clock/consensus, not the leader's: a leader that pauses (GC, network) cannot renew and loses leadership on the store's schedule.

## 3. Election protocol
- All candidates watch the leader key. On absence/expiry, they race to create it with CAS; one wins, gets term T, and announces itself. Losers watch the key again.
- To avoid a thundering herd (hundreds of nodes racing on every failover), use ordered ephemeral nodes or a backoff with jitter; or a queue of waiters where only the first can take over.
- Renewal: leader renews its lease every TTL/3; if renewal fails for a whole TTL, it must **step down** voluntarily (stop acting) and re-enter as a candidate. Acting on the old term is safe if downstream fences on the term; acting after stepping down is not.

## 4. What the leader does (the split-brain rules)
- On becoming leader, it re-reads state it needs (e.g., due jobs) instead of trusting memory from a previous term, and it registers its term wherever it writes.
- Downstream effects (queue partitions, a database row, a lock) validate the term or the lease: a consumer with partition ownership must check the term before committing offsets; a scheduled job insert uses `ON CONFLICT` with term comparison.
- Failover time = TTL + detection + election. A 3-second TTL with TTL/3 renewal gives single-digit-second failover; shorter TTL means more false failovers under GC pauses and packet loss.

## 5. Quorum and the store's failure
- The coordination store itself must be highly available with a quorum (odd number of nodes across zones, consensus like Raft/ZAB). If the store loses quorum, no lease can be renewed, so within TTL all leaders step down - a safe failure (nothing elects) rather than an unsafe one (two leaders).
- Prefer the store's native lease/election (etcd `concurrency` election, ZK ephemeral sequential nodes) over writing your own from scratch in an interview; describe what it does underneath: CAS, session expiry, watches.
- Multi-region: either a single store with cross-region quorum (higher latency to renew, tighter TTL) or per-region leaders for per-region work plus a global leader for global work - name which decisions are per-region vs global.

## 6. Observability and safe operations
- Every election event (term change, leader id, time) is a log/metric; alert on leaders flipping more than N times per hour (a flapping election is usually a slow node or a GC pause).
- Drain a leader on purpose: an operator deletes the lease (or calls a step-down API) and the service re-elects; the leader stops acting immediately on step-down.
- Clients that need to find the leader read the store (with cache) or get a redirect from any node; stale caches are fine if the client retries on a "not leader" response that carries the current term.

## 7. What the interview is really checking
- Lease with TTL + strictly increasing term/fencing token, and why TTL alone is not enough.
- Renew at TTL/3, step down when renewal fails, re-read state on election.
- Fencing at the resource (term checked on write), not just trust in the leader.
- Thundering-herd control on failover.
- Safe failure mode when quorum is lost.

**Trade-offs to name:** short TTL (fast failover; false elections under pause) vs long TTL (stable; slow failover); fencing token at the resource (safe; needs downstream support) vs trusting the lease (simple; zombie writes); single global store (simple; cross-region latency) vs per-region stores (fast; split-brain at region boundary needs policy); steps-down immediately (safe; brief no-leader window) vs keeps trying (faster recovery; risk if it keeps acting).

## 8. Follow-up that separates candidates
"The leader gets a 20-second GC pause while its lease TTL is 5s; the new leader starts; then the old leader wakes and finishes a job it had started." Answer: the old leader's write carries its old term; the database/resource has seen the new term and rejects the stale one (or the insert is idempotent on job id and term compare), so the job is not run twice visibly; the old leader's next renewal fails because the key now belongs to the new term, so it steps down. Without fencing tokens the design is broken - say so.

## 9. The 60-second summary
Leadership is a TTL lease with a monotonically increasing term held in a linearizable consensus store; renew at TTL/3, step down when renewal fails, re-read state when elected; the term is a fencing token checked by every downstream write so a zombie leader cannot corrupt state; failover uses one watcher race with backoff to avoid a herd; the store's consensus gives a safe "no leader" failure when quorum is lost.
