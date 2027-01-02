# Design a lightweight CRM: the system design interview breakdown

**The prompt:** "Sales teams need contacts, companies, deals with stages, and an activity timeline. 5,000 companies, 100,000 users, and every change should be searchable within seconds. Design it."

The interview is about **a multi-tenant data model with custom fields**, **a timeline that is actually an event log**, and **search that stays close to the source**.

## 1. Clarify in one breath
- Entities: contacts, companies, deals, tasks, notes, emails logged. Deals have a pipeline with ordered stages.
- Writes produce an audit/activity timeline per record; the "record page" reads the record plus its timeline.
- Tenants can add custom fields to objects and want them filterable and searchable.

## 2. Multi-tenancy first
- Every table carries `org_id`; every query is scoped by it (row-level security or a mandatory predicate in the data layer).
- Indexes start with `org_id`. A missing tenant predicate is a correctness bug, not just a performance one.
- Large tenants may later be moved to their own shard; the schema does not change.

## 3. Custom fields without a migration per customer
- `field_definition(org_id, object_type, key, type, options)` and `field_value(org_id, object_id, field_key, value_text, value_number, value_date, value_json)`.
- Typed value columns keep filtering and sorting on numbers and dates possible while jsonb holds the rest. Index `(org_id, field_key, value_number)` and `(org_id, field_key, value_date)`.
- Built-in columns stay real columns; only extension fields go through the value table. That keeps the hot core fast and the extension flexible.

## 4. Deals are a state machine with history
- `deal(id, org_id, pipeline_id, stage, amount, currency, owner_id, close_date, stage_entered_at)`.
- Stage transitions are recorded in `deal_stage_history(deal_id, from_stage, to_stage, changed_by, at, duration_seconds)`. The "how long do deals stay in stage X" report is a query over this table, not a batched job.
- Validation: a stage can only move along the pipeline's order, and certain moves require a field (for example `CLOSED_LOST` requires a reason).

## 5. The timeline is an event log
- Write a `timeline_event(org_id, record_type, record_id, kind, actor_id, payload, at)` row on every meaningful change - a note, a stage move, a logged email - in the same transaction as the change where possible.
- Timeline reads are paginated by `(record_type, record_id, at DESC)` with an index on that key. Never let the timeline show data the record user cannot see: project the visibility rule into the event at write time.
- Emails from a connected mailbox are matched to contacts by address and written as events; matching is asynchronous and idempotent on the message id.

## 6. Search near the source
- Full-text search over contacts, companies and deals with `org_id` as a filter. Postgres `tsvector` with a GIN index handles 100k rows per org comfortably; if you outgrow it, CDC into an external search index.
- Index updates are triggered by a queue from the write path, giving "searchable within a second" without blocking the write.
- Store a canonical display field per object so search results render without extra joins.

## 7. Reporting without stopping the database
- Lists and reports are the heaviest reads: materialised views per pipeline for aggregate dashboards, refreshed on a schedule or after N changes.
- Stage duration reports read the history table; they are append-only and cheap to aggregate by day.

## 8. Trade-offs to name
- **EAV vs jsonb vs columns:** typed value columns for the fields you filter on; jsonb for the rare long tail. Pure jsonb is simple but slow to index on arbitrary keys.
- **Synchronous audit vs async:** writing the timeline in the same transaction is consistent but couples the write path; async is faster but can lose an event.
- **One database vs per-tenant shards:** start shared with `org_id` everywhere so sharding later is a routing change, not a rewrite.

## What the interviewer listens for
- `org_id` on every row and every index.
- Custom fields designed so filtering still works.
- Timeline as an append-only log derived from real changes, with visibility applied.
- Search fed from a queue, not inline in the transaction.

**A tenant adds a custom field called "renewal date" and immediately wants to sort deals by it. Which columns and indexes make that work without a schema change?**
