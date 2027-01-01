# Design multi-tenant data isolation for a B2B SaaS: the system design interview breakdown

**The prompt:** "You're building the backend for a B2B SaaS product. Five thousand companies log in, and company A must never see company B's data. One big customer must not slow down everyone else. How do you store it?"

There is no single right answer — the interview is whether you can state the isolation guarantee in one sentence and defend it at the database layer.

## 1. Clarify in one breath
- Tenants are companies; each has many users. A user belongs to one tenant (or a few, with a switcher).
- Data is mostly relational: projects, members, invoices, events. Moderate size per tenant; a handful of tenants are 100× bigger than the rest.
- Requirement: a bug in any service should not be able to leak across tenants. "We filter by tenant_id in the WHERE clause" is the failure mode to beat.
- Schema changes ship weekly; per-tenant ops cost must not grow linearly with sales.

## 2. The three models, and when each wins
- **Shared schema, `tenant_id` on every row + row-level security (RLS).** Default for most SaaS. Cheapest to run and migrate. Safety comes from the database enforcing the filter, not the application.
- **Schema per tenant.** Good when tenants need per-tenant schema or backups and there are hundreds, not tens of thousands, of them. Migrations run N times — budget for it.
- **Database (or shard) per tenant.** Reserved for the few enterprise tenants that demand it (residency, their own encryption key, a noisy-neighbour guarantee) or need to scale beyond the shared pool.
The mature answer mixes them: shared schema for the long tail, a dedicated shard for the top few percent, driven by a tenant → shard routing table.

## 3. The mechanics on a shared schema
- **Enforce with RLS.** Every table has `tenant_id NOT NULL`, every session does `SET app.tenant_id = $1` (from the verified JWT claim, at connection checkout), and each table has a policy `USING (tenant_id = current_setting('app.tenant_id')::uuid)`. App code still writes `WHERE tenant_id = …` for the index — belt and braces.
- **The pool is the trap.** With RLS on a shared connection pool, you must set the tenant on every checkout (or `SET LOCAL` inside the transaction) and reset on return — otherwise the next request inherits the last tenant. If you use PgBouncer in transaction mode, `SET LOCAL` inside the transaction is what works.
- **Tenant id comes from the token, never the request body.** The auth service issues a JWT with `tenant_id` (and role); a middleware resolves it once. A client-supplied `tenant_id` parameter is how tenants get read across.
- **Indexes lead with `tenant_id`.** Every index is composite `(tenant_id, …)`; every unique constraint is per tenant, e.g. `UNIQUE (tenant_id, slug)` — a global `UNIQUE(slug)` is a cross-tenant leak (and a slug-squatting bug).
- **Foreign keys include the tenant.** Composite FK `(tenant_id, project_id)` referencing `(tenant_id, id)` makes it impossible to link a row to another tenant's parent.
- **Caches, queues and storage carry the tenant too.** Redis keys prefixed `t:{tenant_id}:…`, S3 prefixes per tenant, background jobs in the payload carry `tenant_id` and re-establish the session on the worker. A cache key without tenant is a leak waiting for a collision.
- **Soft delete and GDPR.** Deleting a tenant = delete by `tenant_id` in a background job (big tables in batches), plus a hard delete audit trail; for dedicated tenants, drop the database.

## 4. The noisy neighbour
- **Per-tenant quotas and rate limits** at the API (requests/min per tenant) and in the DB (statement timeouts, `max_connections` per tenant via a pooler, per-tenant background job concurrency).
- **Big tenants get their own shard** once they cross a threshold (rows, QPS) — the routing table maps tenant → shard, connections are opened per shard.
- **Fair queueing for async work** (per-tenant queues or round-robin concurrency) so one tenant's import job can't delay everyone's emails.
- **Watch per-tenant metrics** (p95 latency, rows scanned, job lag) and alert per tenant, not just globally — a global p95 can hide one tenant timing out.

## 5. Follow-ups to be ready for
- *"How do you run a migration across 5,000 tenants?"* — Shared schema: once, with the zero-downtime expand/contract pattern. Schema-per-tenant: a tracked migration job per tenant with progress in a table; database-per-tenant: a fleet job with health checks and rollback per tenant. Cap concurrency so migrations don't saturate the DB.
- *"How do you restore one tenant's data without restoring everyone?"* — Shared schema: restore into a scratch DB and copy the tenant's rows (or keep per-tenant export). Dedicated shard: restore just that one. This is a cost argument for sharding big tenants.
- *"What if a bug in a report query forgets the filter?"* — That's the argument for RLS: the policy is the backstop even when someone forgets. Test it: a CI test that a tenant-scoped connection sees zero rows of another tenant.
- *"Cross-tenant admin staff?"* — A separate admin role that can assume a tenant (explicit, audited), not a tenant that sees everything.
- *"What about search?"* — The search index carries `tenant_id` as a filter field and the query always filters by it; per-tenant routing index for the big ones.

## 6. What to say first
"Shared schema with `tenant_id` on every row and Postgres row-level security as the enforcement layer: the tenant comes from the JWT, is set at connection checkout, and every index, unique constraint and foreign key leads with `tenant_id`. Caches, queues and storage are tenant-prefixed for the same reason. The top few tenants get a dedicated shard or database behind a routing table, and per-tenant quotas keep one big customer from starving the rest."
