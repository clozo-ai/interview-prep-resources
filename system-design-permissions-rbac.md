# Design a permissions (RBAC) service: the system design interview breakdown

**The prompt:** "Every customer has teams, roles and permissions. Design the service that answers 'can this user do this?' — fast."

The naive answer is "a role column on the user table". Then the interviewer adds: roles are per workspace, a user is in three workspaces with different roles, some resources are shared with individual people, and the check runs on **every request**. That's when the real answer appears: a dedicated authorization decision point with a cache, and the recognition that **permissions are not a boolean you store, they're a query you evaluate**.

## 1. Clarify in one breath
- Check volume: ~100k authorization checks/sec, because every API call and every UI render asks.
- Latency budget: under 5ms per decision, because it is on every request.
- Tenants: thousands of workspaces, each with its own roles; a user can belong to many.
- Sharing: an object can be shared with one person outside their role — so role alone is not enough.

## 2. The model: RBAC with a relationship layer on top
- **Entities**: user, team/group, role, permission, resource (type + id), workspace/tenant.
- **Role → permissions** is static per tenant: `admin` has `invoice.*`, `viewer` has `invoice.read`. Store as role→permission rows, not in code, so a customer can define a custom role.
- **Assignment**: user has role R in workspace W (and optionally in team T). Effective permission = union over memberships.
- **Relationship/ACL layer** for the exception: `(resource, user) → permission` or `(resource, team) → permission`, for direct shares.
- **Resource hierarchy**: `workspace → project → document`; a permission granted at a parent inherits to children. Say you store grants on nodes and evaluate up the chain.

## 3. The decision service
- One service owns the answer: `POST /check {subject, action, resource}` → allow/deny + reason. Every API and UI asks it, so there is a single place to audit and change policy.
- Evaluate:
  1. Is the subject an owner/admin of the tenant? allow.
  2. Union of roles across the subject's memberships in that tenant/team → does any include the action?
  3. Inherit up the resource tree (workspace grant applies to its projects).
  4. Direct ACL / share on this resource.
  5. Default deny.
- Return the **reason** ("allowed by role editor via team Payments"), which is what makes the UI's "why can't I?" and the audit log possible.

## 4. Performance: cache the decision, not the graph
- Checks are heavily skewed: a user's permissions are asked about hundreds of times per minute. Cache the **resolved permission set per (user, tenant)** with a TTL of a minute or two, and invalidate on role/membership change via an event.
- Second layer: a per-request cache so one page rendering 40 widgets asks once.
- For hot paths, expand the permission set into the API gateway's token claims (a compact list of `resource_type.action` scopes) — but only as a cache with short lifetime, because a revoke must not take an hour.
- Store roles/permissions in a relational DB; cache decisions in Redis keyed by `(user, tenant, resource_type, action)`; invalidate by `user` or `tenant` tag on change.

## 5. Tenants and custom roles
- Every table keyed by `tenant_id` first; role names are per-tenant, so two customers can both have an "editor" that means different things.
- Built-in roles are seeded per tenant at creation and are just rows; a custom role is a copy plus permissions.
- Changing a role fans out an invalidation for its members, not a global cache drop.
- Limits: cap permissions per role and roles per tenant so evaluation stays bounded.

## 6. Failure modes worth naming
- **Stale allow after revoke** — the security-relevant one. Bound staleness with a short TTL plus event-driven invalidation; never cache an allow for longer than a minute without version validation.
- **Fail-open vs fail-closed**: if the service is down, does the request go through? Default deny for sensitive actions (write/delete/export), allow-read for the UI is a reasonable split — say which.
- **The N+1 check**: listing 100 invoices and checking each one is 100 calls → provide a `list` API that answers "which of these ids can the user read".
- **Cycles in groups**: a team can contain a team; make group membership a DAG and detect cycles, or use a closure table.
- **Super-admin**: does it bypass checks? Make it a permission flag with `audit=true`, not a hardcoded username.

## 7. Follow-ups the interviewer will ask
- *What about the UI?* The UI asks the same service with the same subject; the backend still re-checks on write, because the UI is not a security boundary.
- *How do you audit "who could access this document in March"?* Permission changes are events; you can replay or query the audit log of role/membership changes.
- *How do you test it?* Policy tests as code: a table of (role, action, expected) run in CI, plus a deny-by-default test suite.
- *Scaling the decision cache?* Key by user + tenant, shard by user; invalidation events make a 60s TTL an upper bound, not the norm.

## 8. The 60-second answer
"One authorization service answers `can(user, action, resource)`: it unions the user's roles across their workspace and team memberships, inherits grants up the resource tree (workspace → project → document), adds direct shares, and denies by default — returning a reason string for UI and audit. Roles and permissions are rows per tenant so customers can define their own. Performance comes from caching the resolved permission set per user+tenant for about a minute, invalidating by event on role or membership change, and a bulk API so list endpoints don't check N times. The gateway can carry a short-lived scope list as a cache, never as truth. Failure is fail-closed for writes and fail-open for reads; the dangerous bug is a stale allow after revoke, so cache lifetime is bounded and revokes invalidate."
