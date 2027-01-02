# Design a data retention and deletion system: the system design interview breakdown

**The prompt:** "Design retention and deletion for a SaaS platform. Customers set policies like 'delete closed tickets after 2 years' or 'delete inactive accounts after 18 months', customers and regulators ask for an export or a deletion on request, and backups exist. Prove that data is deleted."

The interview is about **finding all the places data lives, deleting it safely without breaking the app, and being able to prove it happened**.

## 1. Clarify in one breath
- Actors: tenant admin (policy), data subject (erasure request), compliance officer (proof), the application services that own the data, the backup system.
- Objects: `data asset` (table, index, object-store bucket, search index, warehouse table, log stream), `policy` (asset, condition, retention), `record` (row/object key), `deletion request` (subject, scope, status), `tombstone` (what was deleted, when, by which policy), `legal hold`.
- Targets: policy-driven deletion runs daily and finishes; erasure requests complete within the legal window (e.g., 30 days) across all assets; the app never reads half-deleted records; proof exists per request.

## 2. Know where the data lives (the asset registry)
- The hard part is not `DELETE FROM tickets`. It is that a ticket's body is in Postgres, its attachments in object storage, its text in a search index, a copy in the analytics warehouse, events in a log stream, and rows in a cache. Maintain a **data asset registry**: every store that holds tenant/user data declares the entity types it holds and how to delete them (a handler per asset: SQL predicate, object prefix, index delete-by-query, warehouse partition).
- Deleting for a tenant or a subject is then a fan-out of handlers, each idempotent and re-runnable. New services must register an asset (a checklist item in the service template), or data leaks "somewhere we forgot".

## 3. Policies as declarative rules
- A policy is `(entity, tenant, condition, retention_period)`, e.g. `ticket`, tenant X, `status = closed`, 2 years from `closed_at`. A scheduler runs daily: query eligible ids in batches (keyset pagination by id/updated_at, never offset), then delete in batches per asset.
- Deletion is **soft then hard**: soft-delete sets `deleted_at` (hidden from reads), then a later hard-delete pass removes rows and cascades to objects and indexes. The gap lets you restore mistakes and lets caches/indexes catch up before the row is gone.
- Legal hold and active litigation override policies: a hold record on an entity pins it; the deletion pass skips held ids and records why.

## 4. Erasure requests and the right to be forgotten
- A subject access/deletion request creates a `deletion request` with scope (all tenants or one), status per asset (pending/running/done/failed), and a deadline. Each asset handler runs, records count deleted and a completion timestamp; the request is `done` only when every asset reports done.
- The identity mapping is the tricky part: "delete user u/123" must find their data in assets that key by email, by order id, or by an old user id. Keep an identity map (subject id -> identifiers used across systems) and require handlers to accept any of them.
- Some rows must be kept for legal reasons (invoices, tax records): declare exemptions per asset with a reason; the request records "kept: invoices (tax law, 7 years)" rather than silently leaving them.

## 5. Backups and the deletion promise
- Backups cannot be edited, so the honest promise is "deleted from the live system now; backups expire according to their retention". Record the request and the backup expiry date; when the backup retention window passes, the data is gone everywhere. Say this in the policy text, and show it in the request's proof.
- Point-in-time recovery restores an old backup: after a restore, a replay of the deletion log re-applies deletions so restored data does not resurrect.

## 6. Proof and audit
- Every deletion writes a **tombstone** (subject/entity id, asset, count, policy or request id, timestamp, actor) into an append-only audit store that is itself retained longer than the data. The proof report for a request lists each asset, the count deleted, the timestamp and any exemptions.
- The audit store must not contain the deleted content itself (a tombstone that has the whole ticket body defeats erasure). Keep ids and counts.
- Metrics and alerts: per-policy bytes/rows deleted per day (a policy that stops deleting is a bug), request age vs deadline, failed handlers.

## 7. What the interview is really checking
- An asset registry with per-asset delete handlers - the only way to cover every copy.
- Declarative policies + keyset-paginated batch jobs + soft-then-hard delete + legal hold.
- Subject requests tracked per asset with identity mapping and exemptions.
- Honest backup story and restore replay.
- Tombstones as proof, without leaking content.

**Trade-offs to name:** soft then hard (recoverable; two passes) vs immediate hard delete (simpler; no undo); per-asset handlers (complete coverage by construction; all assets must implement) vs central delete (simple for one DB; misses warehouses); shared tombstone store (single proof; its retention outlives data) vs per-asset logs (distributed proof); synchronous erasure on request (fast promise; load spikes) vs batched within the deadline (smooth; slower).

## 8. Follow-up that separates candidates
"A tenant asks to delete one user; the search index lags by 5 minutes and the warehouse only loads nightly." Answer: the request runs the handlers: Postgres row soft-deleted then hard-deleted, objects removed by prefix, search index delete-by-query issued and confirmed, warehouse handler flags the subject for tombstones to be applied to the nightly partition and confirms on next load. The request stays `running` until the warehouse handler reports done, or the warehouse handler marks the row deleted logically now and the nightly job drops it physically; the proof records both times. The deadline is days, so a nightly warehouse step is fine - but it has to be tracked, not forgotten.

## 9. The 60-second summary
Keep an asset registry and one idempotent delete handler per store; express retention as declarative policies that batch-delete with soft-then-hard passes and honor legal holds; erase subjects via tracked requests across all assets using an identity map and declared exemptions; be honest and specific about backups and replay the deletion log after restores; write content-free tombstones as proof and alert when a policy stops deleting.
