# Design a load balancer: the system design interview breakdown

**The prompt:** "Design the layer-4/layer-7 load balancer that sits in front of thousands of backend servers: distribute traffic, health check, remove dead nodes, and keep connections alive through deploys."

The interview is about **connection state, health semantics, and the difference between balancing at the packet level and the request level**.

## 1. Clarify in one breath
- Actors: client, LB fleet (behind a VIP or DNS), backend pool, control plane that configures pools.
- Objects: `listener` (ip:port, protocol), `pool` (backends with weights), `health_check`, `session_affinity` rule.
- Targets: add a backend with zero dropped connections; detect a dead backend in seconds; support TLS termination and HTTP/2; survive an LB node dying (another takes the VIP).

## 2. L4 vs L7 — say the difference first
- **L4** forwards TCP/UDP packets, balancing is per connection: it cannot see HTTP headers, so stickiness and routing by path need a hash on 5-tuple or an application signal. It is cheap: one connection = one backend, kernel-level forwarding (IPVS/eBPF/DSR).
- **L7** terminates TCP/TLS, parses HTTP, and picks a backend **per request**. That enables path routing, canary by header, retries and request-level metrics — at the cost of a second connection and a full HTTP parse.
- Most interviews expect: L4 at the edge for raw throughput, L7 inside for service routing. Name both, then pick one to go deep on.

## 3. Connection handling
- Terminate TLS at the LB with a session cache; use keep-alive to backends so a request does not pay a TCP handshake. The expensive resource is **open backend connections**, so cap per-backend concurrency (e.g. 100 in-flight per backend) and queue in the LB with a timeout and then shed load (503) — an LB that queues unboundedly turns a slow backend into a dead app.
- Graceful drain: on deploy or scale-down, stop assigning new connections to the backend, let in-flight requests finish within a drain timeout (e.g. 30s), then close. Health checks alone cannot do this — add a `draining` state in the control plane.

## 4. Health checks and outlier ejection
- Two layers: an **active** check (GET /healthz every 2s, 3 failures → unhealthy) and **passive** detection from real traffic (5xx or timeouts over a sliding window → eject for 30s, half-open probe after). Passive detection catches the case where /healthz lies because the DB pool is exhausted.
- A backend that returns 200 but takes 4s is worse than a dead one: track latency percentiles per backend and shift weight away (slow-start, least-connections, EWMA latency) instead of only up/down.
- Health checks run from the LB nodes, so a network partition of one LB node must not flap the whole pool: require a quorum of LB nodes to agree, or run checks from a separate control plane.

## 5. Algorithms
- Round robin: fine for homogeneous backends. Least-connections: better when request cost varies. Consistent hashing: for cache affinity (and then a backend removal moves only its share of keys). Power-of-two-choices: pick two at random, send to the less loaded — near-optimal with no coordination.
- Sticky sessions: hash on a cookie or client IP; remember that on a backend removal, sticky clients get bounced — keep session state in a shared store so stickiness is an optimisation and not a correctness requirement.

## 6. The LB fleet itself
- DNS/anycast VIP with ECMP: all LB nodes share the VIP, so one dying just stops receiving packets, and clients reconnect to a healthy one. Use DSR (direct server return) so responses bypass the LB for large payloads.
- TLS session tickets / SNI certs need to be replicated to every LB node: keep certs in a central store, hot-reload on change, and give new nodes the current ticket key so resumption still works.

**Trade-offs to name:** L4 simple/fast vs L7 aware; queue at LB (smooth bursts) vs shed early (keep latency); active checks (fast detection, probe load) vs passive (real signal, slower); sticky vs shared state.

## 7. Follow-up that separates candidates
"A backend is removed during a rolling deploy and 2% of requests get 502." Answer: 502s come from the LB still routing to a backend that has stopped accepting — the LB must honour the `draining` flag before the process stops listening, keep-alive connections must be closed gracefully, and in-flight requests must be allowed to complete within the drain timeout.

Full breakdown in the repo: `system-design-load-balancer.md`.
