# Design service discovery: the system design interview breakdown

**The prompt:** "Design service discovery for a platform where 3,000 service instances start and stop every hour across three regions. Callers need to find a healthy instance of a service by name, and instances need to register themselves."

The interview is about **registration without a human, health that is judged by someone other than the dying process, and a read path that callers can trust when the discovery store is slow**.

## 1. Clarify in one breath
- Actors: instances (register, heartbeat), clients (resolve a name to endpoints), health checkers, operators (drain a service/zone), the discovery store.
- Objects: `service` name, `instance` (host, port, zone, version, weight), `health` (passing, warning, critical), `lease` (TTL), `route policy` (zone preference).
- Targets: resolution p99 <5ms from cache; a dead instance is out of rotation within ~10-30s; a region can lose the discovery store and callers keep working; no stale instance pinned forever.

## 2. Registration and leasing
- Instances register on start with a TTL lease and renew every few seconds; if renewals stop, the lease expires and the instance is removed. This handles hard crashes (no graceful deregister).
- Registration is per instance id (host + port + a generated boot id), so a restarted instance replaces its own stale record rather than adding a duplicate. Registration is idempotent and carries version/zone metadata for routing.
- Graceful shutdown: the instance first sets its health to draining (callers stop new requests), waits for in-flight work, then deregisters.

## 3. Health is external
- The instance's own heartbeat says "I am alive", not "I am able to serve". A separate health checker probes the instance's readiness endpoint; readiness is what gates routing. The two are separate fields: `lease active` and `ready true/false`.
- Health checkers run per zone (so a zone network split does not mark the other zones' instances down). N consecutive failures flips readiness; hysteresis (a few successes) flips it back so flaps do not thrash the routing table.

## 4. The read path: local cache plus push
- Callers do not query the discovery store on every request. A client-side resolver keeps an in-memory list per service, refreshed by watching the store (long-poll or streaming) and by periodic full re-sync (e.g., every 30s) to self-heal missed events.
- The resolver picks instances with a load-balancing policy (round robin, least requests, zone-aware: prefer local zone, spill to others when local healthy count is low). Instance weights let operators canary a new version.
- Read availability: the resolver serves from cache if the store is down and marks the snapshot stale. Callers can still reach healthy instances; new deployments are delayed, which is the right failure mode.

## 5. The store itself
- Needs a strongly consistent, highly available, low-latency KV/registry. Options: etcd/ZooKeeper (consensus, small data, many watchers), or a purpose-built registry on top of a replicated KV with a lease primitive. Shard services across replicas by name hash if one cluster cannot carry watches for everything.
- Scale note: 3,000 instances renewing every 5s is ~600 writes/s and the same in watches - small. The heavy part is fan-out of change events to many callers; a per-zone fan-out layer caches the registry and serves callers in that zone.
- Cross-region: each region has its own copy of the registry of services in that region; resolving a service that exists in other regions queries the remote zones through the fan-out layer with a cached result. Deciding "do we fail over to another region" is a routing policy on top, not the registry's job.

## 6. Failure modes to name
- Discovery store partition: each zone's fan-out keeps serving its last snapshot; the registry's consensus requires a quorum, so writes (registrations) pause in the minority partition, reads keep flowing.
- Instance healthy but overloaded: health is a signal, load balancing is the other; a circuit breaker at the caller ejects an instance that keeps timing out regardless of registry health.
- Stale ready=true after a partial network failure: callers' own failure detection (eject on errors, retry with retry budget) covers what the registry cannot see.

## 7. What the interview is really checking
- TTL leases + idempotent registration + graceful drain.
- Readiness as an external probe, separate from the heartbeat, with hysteresis.
- Client-side cache with push + periodic resync, so resolution survives registry trouble.
- Zone-aware routing, weights for canaries, and how the registry scales by shard/fan-out.
- The registry is not a load balancer; callers eject on their own observed errors.

**Trade-offs to name:** client-side cache (fast, resilient; staleness) vs server-side proxy (simpler clients; extra hop); heartbeat-only health (simple; misses wedged processes) vs external probes (accurate; extra traffic); strong consistency in one registry chain (safe writes; quorum dependence) vs per-region registries (availability; cross-region routing complexity); short TTL (fast removal; more write load) vs long TTL (less load; slow eviction).

## 8. Follow-up that separates candidates
"A zone loses its connection to the discovery store's leader for 10 minutes while 200 instances there are restarting." Answer: the zone's fan-out serves cached lists for existing services; new registrations wait in the instance's retry loop and the instance is not routable via the registry yet, but callers in the zone that have a cached list of that service keep routing to the older instances. When quorum returns, registrations flush idempotently and new instances become visible. If the routing policy allows it, a capacity call can spill to another zone.

## 9. The 60-second summary
Instances register with TTL leases and renew; readiness comes from an external probe with hysteresis; callers keep a local snapshot fed by watches and periodic resync, pick with zone-aware balancing and can eject bad instances on their own errors; the registry is a consistent, sharded KV with a per-zone fan-out for watchers; graceful drain before deregister.
