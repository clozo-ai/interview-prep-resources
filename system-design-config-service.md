# Design a configuration service: the system design interview breakdown

**The prompt:** "Design a configuration service for a company with 2,000 microservices. Services read config (feature toggles, limits, endpoints, secrets references) at startup and at runtime; config changes must roll out safely and be auditable."

The interview is about **fast reads everywhere, safe writes that cannot take down a fleet, and a clear line between config and secrets**.

## 1. Clarify in one breath
- Actors: service instances (read), engineers (edit via UI/API/PR), release pipeline (promote between environments), on-call (rollback).
- Objects: `namespace` (service/env), `key`, `value` (typed), `version`, `environment` (dev/stage/prod), `override` (per region/cluster), `change` (who, when, diff), `watch`.
- Targets: read p99 <10ms in-region; changes visible to watchers in <1s; a bad change can be rolled back in seconds; every read is versioned; config available even if the config service is briefly down.

## 2. Read path: local cache with a version
- Each service embeds a small client that keeps a local snapshot of its namespace, loaded at startup and updated by a watch (long-poll or streaming). Reads hit memory, not the network. The snapshot has a monotonically increasing `version`.
- The config service holds the authoritative version per namespace in a strongly consistent store (a small SQL database or etcd-style KV with CAS on version). Writes are compare-and-set on the current version, so two editors cannot silently overwrite each other.
- Availability: the client keeps the last good snapshot on disk; if the config service is unreachable at startup, the client starts with the cached snapshot and records staleness. Services decide whether to fail open or closed - the client surfaces the version and age.

## 3. Write path: draft, review, promote
- Editing creates a new `version` as a full snapshot (or a patch applied to the head), recorded as a `change` with author, diff and optional ticket link. Nothing is mutated in place, so history is the list of versions and rollback is "make version N the head" - a CAS write, no data restoration.
- Promotion: dev -> stage -> prod copies a version pointer across environments; prod has its own version pointer. Region/cluster overrides are layered on top of the base with a documented precedence (override > env > default).
- Validation before commit: schema per key (type, range, enum), plus invariants the service registers ("replica count >= 2"). Invalid writes are rejected at the API, not discovered by an incident.
- Guardrails for fleet-wide risk: a change can be rolled out to a percentage of instances first (the client checks a deterministic hash of instance id against the rollout percentage in the snapshot), or a canary namespace alias. Full rollout after the canary holds.

## 4. Watches and propagation
- Watch requests carry the client's current version; the server returns the new snapshot or a "no change" after a timeout (long-poll), which is cheap at scale because most namespaces change rarely.
- For 2,000 services x many instances, watching the config service directly is heavy; put an in-region fan-out cache (a small sidecar or regional replica) that aggregates watches and is fed by the authoritative store. Instances connect to the nearest replica.
- Push must be idempotent: a client receiving version V twice just keeps one snapshot. Eventual consistency is fine because config is versioned - the "which config was live when" question is answered by the version each request logs.

## 5. Config vs secrets
- Config holds non-sensitive values and **references** to secrets (a secret name, not the secret). Secrets live in a secrets manager with its own access control and rotation; the config client fetches the referenced secret value separately and caches it.
- This keeps the config diff and audit log free of secret material, lets secrets rotate without a config version bump, and lets auditors see who changed config without exposing values.
- Sensitive config values (pricing rules) can be marked sensitive: shown masked in the UI, readable by services with the right role.

## 6. Audit, rollback and blast radius
- Every read can log the version it used (sampled or per-request header), so an incident review can say exactly which config each pod ran. The change log answers "who changed what when".
- Rollback = set head pointer to the previous version (CAS). Because writes are versioned snapshots, rollback is instant and itself audited.
- Kill switch: a well-known key (e.g., `disable_payments_v2`) plus a "freeze namespace" flag that blocks writes during an incident.

## 7. What the interview is really checking
- Local snapshot + version + watch, so reads do not depend on the config service being up.
- Immutable versioned writes with CAS, validation and promotion; rollback as a pointer move.
- Layered overrides with clear precedence, canary/percentage rollout.
- Secrets by reference, not by value.
- Audit of change and of which version was live.

**Trade-offs to name:** full snapshots per version (simple diff and rollback; storage grows) vs patches (compact; replay complexity); long-poll watch (simple; many connections) vs streaming (efficient; stateful) vs client polling (simple; slower); strong consistency on writes in one store (safe; single region) vs multi-region active-active (harder CAS); fail-open on stale config (services stay up) vs fail-closed (safer for limits).

## 8. Follow-up that separates candidates
"An engineer sets `max_orders_per_minute` to 1000000 instead of 1000 and deploys it to all 500 checkout pods; how does your design contain it?" Answer: schema validation can bound it if the service registered a max; failing that, percentage rollout means 5% of pods see the bad value for the canary window while metrics on the namespace stay healthy, so the roll back is a pointer move to the previous version, watches deliver it in <1s, and the "which version was live" log lets you confirm every pod is back.

## 9. The 60-second summary
Authoritative versioned store per namespace with CAS writes, validation and promotion across environments; clients hold a local snapshot and watch for new versions, so reads never depend on the service being up; overrides layer by region with a fixed precedence; percentage rollout and instant rollback via version pointer; secrets by reference; every change audited and every runtime tagged with the version it used.
