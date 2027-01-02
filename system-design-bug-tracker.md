# Design an issue tracker (bug tracker): the system design interview breakdown

**The prompt:** "A company of 50,000 developers files bugs and feature requests in a tracker. Every issue has a state, comments, labels, an assignee, and a watcher list; every change emails the watchers. Engineers want a fast board that updates live. Design it."

The interview is about **a workflow state machine**, **a mutation log that feeds notifications**, and **a board that must be live without hammering the database**.

## 1. Clarify in one breath
- An **issue** belongs to a **project**; a project belongs to an organisation.
- Issues change state through a **workflow** (open → in progress → in review → done), and only some transitions are legal.
- Every field change is an **event**; notifications, the activity feed, and search indexing are all consumers of that event.
- Users read issues in two shapes: a single issue page, and a board/list (many issues, filtered).

## 2. The issue is a row; its history is a log
- `issue(issue_id, project_id, title, description, state, assignee_id, reporter_id, labels[], priority, version, created_at, updated_at)`.
- `issue_event(event_id, issue_id, actor_id, type, field, old_value, new_value, created_at)` — append-only, the activity feed and audit trail.
- Mutations carry the `version` the client last saw: `UPDATE issue SET ... , version = version + 1 WHERE issue_id = ? AND version = ?`. Zero rows updated means someone else changed it — return 409 with the new version. That is optimistic concurrency in one statement, and it is what stops two engineers silently overwriting each other.
- The event is written in the **same transaction** as the issue row. If it is not, the feed and reality diverge, and that is the bug you cannot debug later.

## 3. Workflow as a state machine, validated once
- Legal transitions are configuration per project: `(from_state, to_state, allowed_roles, required_fields)`.
- Validate transitions in one place on the write path; a transition that needs a field (e.g. resolution → required when moving to done) is rejected before the write, with a message the UI can show.
- Keep the configuration cached per project with a version — it changes rarely and is read on every mutation.

## 4. Streams and watchers: who gets told
- Two kinds of subscription: **explicit watchers** (a row per user per issue) and **implicit** (assignee, reporter, commenter).
- A notification fan-out worker consumes `issue_event`, resolves recipients (explicit ∪ implicit, minus the actor), applies the user's preferences (email digest vs instant), and enqueues email/push.
- Fan-out is at-least-once; dedupe by `(event_id, user_id)` so a retry does not send two emails.
- A project with 500 watchers is a 500-row fan-out: fine. A project where every issue notifies everyone is a product decision you should question — default to "involved people", not "the whole org".
- Batch: a user who edits five fields in one save produces one event per field but one email — group by `(issue_id, actor_id, minute)` in the worker.

## 5. The board must be fast and live
- Board queries are filtered lists (`project_id`, `state`, `assignee`, `label`) sorted by priority/updated_at. Index on `(project_id, state, updated_at DESC)` and accept that a project with 50,000 open issues is paginated, not loaded whole.
- Live updates: the client opens a websocket (or SSE) channel per project and receives the same `issue_event` stream, filtered server-side to the open board's query. On reconnect, the client sends the last event id it saw and gets the delta — no full reload.
- The event stream is the fan-out bus, not the database: publish after commit (transactional outbox) so a rolled-back write never pushes a phantom card.
- Search (full text + filters) is a separate index fed by the same event stream; the board never runs a text search on the primary table.

## 6. Attachments, comments, links
- Comments are rows tied to `issue_id` with their own ordering (created_at, id) and are also events for notifications.
- Attachments go to object storage; the upload is a separate request that returns a URL, then the URL is attached to the issue — never stream files through the API server.
- Links between issues (`blocks`, `duplicates`, `relates to`) are an edge table; deleting an issue tombstones the edges rather than cascading deletes across projects.

## 7. Multi-tenancy and scale
- Shard by `project_id`: one project's issues, events and board queries stay on one shard; cross-project views (my assigned issues) are a small denormalised index per user that the event stream updates.
- Big orgs want cross-project reporting: that is a read replica or warehouse, never a query on the write path.
- Retention: events are kept forever for audit, but the feed page only reads the last N; partition events by month so old partitions can be compressed.

## 8. Edges worth naming
- **Bulk edits** (close 300 issues): one request, a job, one event per issue, one grouped notification.
- **Imports** from another tracker: idempotent by external id, so a retried import does not double every issue.
- **SLA timers**: "first response in 4 hours" is computed from event timestamps by a scheduled sweep, not by storing a deadline on every issue at creation.

## 9. What the interviewer is listening for
- "The issue row and its event are written in one transaction, and notifications consume the event."
- "Optimistic concurrency via a version column is the whole of conflict handling."
- "The websocket pushes the same event stream the notifications use, with reconnect-by-last-event-id."
- "The workflow is a cached state machine, validated at one point on the write path."
