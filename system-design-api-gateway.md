# Design an API gateway: the system design interview breakdown

**The prompt:** "You have 40 internal services. Design a single gateway that all external clients call, handling auth, rate limits, routing, and versioning."

The shape is **a stateless edge**: authenticate, throttle, route, and observe — without becoming a bottleneck or a single point of failure.

## 1. Clarify in one breath
- One public entry point for mobile, web and partner clients; services stay private on an internal network.
- Core jobs: TLS termination, authentication and scopes, per-client rate limits, request routing to services, response aggregation for a few known screens, version mapping, and metrics/tracing.
- Non-goals: business logic. If the gateway needs the database to answer, that belongs in a service.
- Traffic: say 50k req/s peak, p99 budget 20–30 ms added latency.

## 2. Stateless data plane, config-driven control plane
- The data plane is a pool of identical proxy instances behind a load balancer (Envoy/Nginx or an in-house Go proxy). Nothing user-specific is stored in them — state is in Redis for rate limits, in a token cache for auth.
- Routing rules come from a **control plane**: a config store (etcd/git) that pushes route table changes to every instance with a version. Rolling the config is faster and safer than redeploying the proxy.
- Route config per path: upstream service, timeout, retry policy, auth requirement, rate-limit bucket, request/response transforms.
- Health checks per upstream; a dead instance is ejected from the pool without the gateway restarting.

## 3. Auth and identity
- Clients send a short-lived access token (JWT) plus a refresh flow. The gateway **verifies** the signature locally against cached keys — no call to the auth service per request.
- When a token is revoked or scopes change, the cache is invalidated by a version or TTL of seconds; the gateway attaches `X-User-Id`, `X-Scopes`, `X-Request-Id` headers to the upstream request and strips any client-supplied versions of them.
- Partner API keys get the same treatment: key → scopes, cached; unknown key rejected at the edge, never reaches a service.
- mTLS between gateway and services, so a service trusts the header only because it came from the gateway.

## 4. Rate limits and quotas
- Per client + per route limits in a sliding-window or token-bucket counter in Redis (or locally sharded counters with a small overshoot). Reject early with 429 and `Retry-After`; the gateway must shed load before the service does.
- Distinguish limits that are **per client** (fair use) from **per user** (abuse). Return `X-RateLimit-Remaining` so clients can back off.
- A global circuit breaker per upstream: if error rate crosses a threshold, fail fast with 503 for a few seconds instead of piling on. Budget by timeout: gateway timeout < client timeout < load balancer timeout.

## 5. Versions and aggregation
- Clients call `/v1/...`; the gateway maps versioned public paths to internal service paths. Adding a field is non-breaking; a breaking change ships as a new version mapped in the route table, and old versions retire on a published schedule.
- For a few mobile screens that need 4 calls, offer a **BFF route**: the gateway fans out in parallel, merges the JSON, and returns one response. Keep this deliberately small — each BFF route is code the gateway team owns.
- Request and response size limits, header normalisation, and gzip/br compression at the edge.

## 6. Observability and failure modes
- One `X-Request-Id` generated at entry, propagated everywhere; structured access logs with client id, route, upstream, status, latency.
- Per-route metrics: request rate, error rate, p50/p99, upstream errors vs gateway errors. The on-call question must be answerable from the dashboard: "is it us or the service?"
- Retries only for idempotent methods, with a budget and jitter; a retry on POST without an idempotency key causes double charges.
- The gateway is the blast radius: deploy config changes canaried to 1 instance, then 10%, with automatic rollback on error rate.

## 7. Follow-ups you should expect
- *"How do you avoid the gateway being a SPOF?"* Multiple instances across zones, no sticky state, health checks; DNS + LB in front.
- *"WebSocket / streaming?"* Same gateway, a separate listener pool with long idle timeouts and connection-aware balancing.
- *"Per-client timeouts."* Route-level defaults overridden by client tier (partners get longer).
- *"Can it do request validation?"* Schema validation for public routes at the edge to reject garbage cheaply; semantic validation stays in the service.
- *"How do you roll out a new service version?"* Weighted routing in the route table (e.g. 10% of traffic to v2), then 100%.

## 8. What good sounds like
"A stateless proxy pool verifies JWTs locally with cached keys and attaches identity headers, enforces per-client and per-user rate limits from Redis, routes by a versioned path table pushed from a control plane with timeouts, retry budgets and circuit breakers per upstream, and emits per-route metrics and a propagated request id — with business logic kept out of the gateway so it stays thin and fast."
