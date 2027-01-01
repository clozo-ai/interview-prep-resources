# Design a distributed lock service: the system design interview breakdown

**The prompt:** "Design a service that lets several machines take a lock on a shared name, so only one of them runs a job at a time. It must not release a lock by mistake when the holder is slow."

The shape is **a small state machine with big failure questions**: acquire, renew, release — and every one of them must be safe when the network splits.

## 1. Clarify in one breath
- Interface: `acquire(name, ttl)` returns a fencing token or fails; `renew(name, token)`; `release(name, token)`. No blocking wait needed unless asked.
- Safety requirement: two clients never both believe they hold the lock at the same time for the same name.
- Liveness: if a holder dies, the lock frees itself after its TTL.
- Why TTL alone is not enough: the holder may pause (GC, VM stall) past its TTL, the lock expires, another client takes it, and the old holder wakes and writes anyway. That is why the token must be **fencing**.

## 2. The core data model
- A lock is a row: `name → (owner_token, expiry, fencing_number)`. Acquire is an atomic **compare-and-set**: insert if absent, or replace if `expiry < now`, and increment `fencing_number`.
- Put it in a replicated consensus store (etcd / ZooKeeper / a Raft-backed table). This is the one place where a single leader with a log is worth the cost: the CAS must survive a node failure without two leaders.
- The token is unique per acquisition (random or fencing number + owner id). Release is `DELETE IF token matches` — so a slow old holder cannot free someone else's lock.
- Return the **fencing number** to the caller; the protected resource (storage, queue) must reject writes with a lower fencing number than it has seen. That closes the pause window.

## 3. Lease, renewal and clock
- The TTL is a **lease**: the holder renews every `ttl/3` while it is working. If renewals fail for a whole TTL, it stops work and assumes it lost the lock.
- Never rely on wall clocks across machines for expiry comparisons inside the store — let the store's leader own the clock and compare there; clients only track elapsed time from their own monotonic clock.
- Clock drift across clients only affects *when* they try to renew, not correctness, because the store decides expiry.

## 4. What happens on every failure
- **Holder crashes:** no renewals; the row expires after TTL; the next acquirer sees `expiry < now` and takes it with a higher fencing number.
- **Network partition between holder and store:** holder cannot renew, so it must stop before TTL elapses ("I might have lost it"). The cost is conservative early release; the benefit is no overlap.
- **Store leader fails:** a new leader is elected from the log; the CAS still holds because it is the log's order that defines who won.
- **Client retries an acquire after a timeout:** ambiguous — it may have acquired. Make acquire idempotent per request id, or let the client use the returned token and treat a retry as a fresh acquire with a new token; the older one will expire.

## 5. Scale and hot locks
- Locks are small and short-lived, so one store handles tens of thousands; shard by lock name hash if you need more, since locks on different names are independent.
- A hot lock (one job everyone wants) is a queue in front of the lock: waiters poll with jitter and backoff, or get a watch notification. Do not let every waiter poll every 10ms.
- Keep the lease table in memory with a WAL on the leader for speed; snapshot periodically.

## 6. Follow-ups you should expect
- *"Why not just Redis SETNX with a TTL?"* It works when a lost lock is cheap. It is not safe for correctness under failover unless you use a consensus-based algorithm (Redlock was designed for this and is still debated) — and even then you need fencing tokens for the paused-holder case.
- *"How does the resource use the fencing token?"* Store the highest token seen; reject any write with a lower one. That is the only real guarantee against an expired holder.
- *"Read-heavy case?"* Clients can read the current holder from followers; only writes go through the leader.
- *"Fairness?"* Add a ticket queue per lock name if starvation matters; the lock itself just decides exclusivity.
- *"What if the client is paused for 10 seconds with TTL 5 seconds?"* It wakes, thinks it still holds it, but its token is lower than the current holder's — the resource rejects its write.

## 7. What good sounds like
"A Raft-backed store holds each lock as a row with owner token, expiry and a monotonic fencing number; acquire is an atomic compare-and-set on expiry; holders renew every TTL/3 and stop if renewal fails; release is delete-if-token-matches; and the protected resource rejects writes with a stale fencing number, which is what actually makes it safe."
