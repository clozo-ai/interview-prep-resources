# Design an audit log system: the system design interview breakdown

**The prompt:** "Design a system that records every action a user or service takes, so that six months later you can answer who changed what, when, and from where."

The trap is answering "add a row to an `audit_log` table". An audit log is not a log for debugging — it is **evidence**. It has to be append-only, tamper-evident, queryable by actor and by resource, and it has to survive someone deleting the row it describes.

## 1. Clarify in one breath
- Volume: 50k writes/sec at peak (every click on a money-moving screen, every admin action, every API key change).
- Retention: 1 year hot, 7 years cold for regulated tenants.
- Read pattern: "show me everything that happened to invoice 8821" and "what did admin@acme do last Tuesday" — both are rare, so reads never justify slowing writes.
- Requirement that decides the design: **append-only and tamper-evident**. Nobody, including an admin, can quietly rewrite history.

## 2. The record itself
- Every event is a fact: `actor` (user id, service id, or "system"), `action` (verb, e.g. `invoice.updated`), `resource` (type + id), `before`/`after` (only the changed fields, not the whole object), `timestamp`, `request_id`, `source_ip`, `tenant`.
- Store `before`/`after` as a diff of the changed keys. Full snapshots of a 200-field record on every edit bloat storage 20x and leak fields nobody asked to audit.
- Schema is versioned. When a new field is added, old events stay valid; the reader tolerates missing keys.

## 3. The pipeline: do not write to the database on the request path
- The request handler emits the audit event to an in-process buffer or a local outbox row in the **same transaction** as the change it describes. That outbox is what makes "the change committed but no audit row" impossible.
- A relay tails the outbox and publishes to a durable queue (Kafka, partitioned by `tenant + resource_id` so all events for one invoice land in order).
- Consumers append to the store: an append-only table partitioned by month, or an object-store lake of Parquet files for long retention. No updates, no deletes.
- Reads go through a separate query service, never the write path.

## 4. Making it tamper-evident
- Each event carries `prev_hash` (the hash of the previous event in its partition) and its own hash over the payload. Changing one row breaks the chain from that point — a nightly job re-verifies the last N days.
- A simpler, often accepted variant: hash each day's partition into a Merkle root and publish/anchor it (write it somewhere the app cannot edit, or sign it). The interviewer usually accepts either as long as you say why: *detecting* tampering, not preventing it.
- Backups are immutable: object lock or write-once storage for the cold tier.
- Nobody gets UPDATE or DELETE on the table — a database role, not a convention.

## 5. Queries that actually get asked
- "History of resource X": index on `(tenant, resource_type, resource_id, timestamp)` — this one index covers the most common screen.
- "What did user Y do": index on `(tenant, actor, timestamp)`.
- Free-form search ("everything touching billing last week") goes to the lake, not the hot table.
- Return the diff, not raw JSON, so the UI can render "status: draft → sent".

## 6. Failure modes worth naming
- **Lost event**: the outbox row is written in the same transaction as the change, so a crash loses neither or both. The relay retries; consumers are idempotent on `event_id`.
- **Duplicate event**: at-least-once delivery means duplicates are normal; dedupe on `event_id` at the consumer.
- **Out-of-order**: per-partition ordering keeps one resource's history in sequence; across resources, order does not matter, so don't pay for a global order.
- **PII in the audit log**: an audit log outlives the user record and can't be edited, so deleting a user is awkward — store the id and a snapshot of the display name at the time, and plan the redaction job up front.
- **Cost creep**: audit volume grows forever; tier to object storage after 90 days and query it with SQL when needed.

## 7. Follow-ups the interviewer will ask
- *How big does it get?* 50k/sec × 500 bytes × 86,400 ≈ 2TB/day raw, ~5–10x less once compressed in the lake.
- *Does the audit write slow down the request?* No — the outbox insert is local and in the same transaction; everything else is async.
- *Can a service write a false event?* It can write only what it did; the hash chain and signed daily root make later edits detectable.
- *Multi-tenant isolation?* Partition and index by `tenant` first; a tenant can export its own audit trail without touching anyone else's.

## 8. The 60-second answer
"Every change writes an event to an outbox row in the same transaction: actor, action, resource, a diff of before/after, timestamp, IP, request id. A relay ships events to a queue partitioned by tenant + resource, and consumers append them to an append-only, monthly-partitioned store — no updates, no deletes, enforced by DB role. Each event carries the hash of the previous one, and a signed daily Merkle root anchors the chain, so tampering is detectable. Reads use two indexes — resource history and actor history — plus a lake for free-form queries. It's at-least-once with idempotent consumers, per-resource ordering, PII redaction planned from day one, and cold tier in immutable object storage for the long tail."
