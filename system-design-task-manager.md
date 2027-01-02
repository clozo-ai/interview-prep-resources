# Design an offline-first task manager (to-do app): the system design interview breakdown

**The prompt:** "A task manager has 15 million users. Every user keeps lists, tasks, due dates and subtasks on three devices: phone, laptop, web. Edits must work offline and converge when devices come back. Reminders must fire on time. Design it."

The interview is about **per-user replicated state**, **merge conflicts without a central lock**, and **timers that survive a server restart**.

## 1. Clarify in one breath
- A **workspace** belongs to a user (or a small shared team); a **list** belongs to a workspace; a **task** belongs to a list; a **task** can have subtasks, tags, a due date and a reminder.
- Every device can edit offline, including creating tasks.
- When two devices edit the same field, the result must be one of the two values, never a blend, and never a lost task.
- Reminders fire once per task per due time, even if the phone was offline when the time passed.

## 2. The unit of sync is an operation, not a row
- Each device appends operations to a local log: `op_id (uuid), entity_id, field, value, op_ts_client, op_seq, device_id`.
- The server accepts an op if its `op_id` is new (unique index), so retries over a flaky connection are harmless.
- The server assigns a monotonically increasing `server_seq` to every accepted op per user. Sync is: push my pending ops, then pull `server_seq > my_last_seq`.
- Row state is a projection: `task` table plus a `task_op` log. If the log is append-only, a bad merge is a bug you can replay; without it, a bug is data loss.

## 3. Conflict resolution you can state in one sentence
- Per field, **last-writer-wins by server_seq** for scalar fields (`title`, `notes`, `due_at`). Last-writer means last accepted by the server, not last wall-clock on the device, so a phone with a wrong clock cannot overwrite everyone.
- For membership (lists, tags), use an **OR-set**: adds and removes carry op ids, so add on device A and remove on device B resolves deterministically instead of resurrecting the item.
- Deletes are tombstones with `deleted_at`; a tombstone must outlive the longest offline period you promise (90 days), then a compaction job can drop it.

## 4. Reminders are not a query on the task table
- A reminder is its own row: `(reminder_id, task_id, user_id, fire_at_utc, fired, device_hint)` written in the same transaction as the due date change.
- The scheduler keeps a time-ordered bucket per minute and reads the next bucket: `WHERE fire_at_utc BETWEEN ? AND ? AND fired = false`. Never scan all tasks for "due now".
- A completed or rescheduled task cancels the old reminder by setting `reminder_id = null` on it - the scheduler skips reminders with no owner on read, so cancellation is a write, not a race.
- "Remind me at 9am local" stores `fire_at_utc` computed from the user's IANA timezone at write time. A timezone change updates pending reminders as a small background job, not as a recompute of all tasks.

## 5. Shared lists
- A shared list is a small consensus problem among a handful of editors: same op log, with the list id as the sync boundary instead of the user id.
- Permission check happens on write: `(list_id, user_id) -> role`. The pull query filters by membership, so a removed member stops receiving ops but keeps their local copy.
- Presence ("who is typing") is ephemeral and lives in memory or Redis with a 30s TTL - never in the op log.

## 6. Storage and sharding shape
- Shard by `user_id`: one user's tasks are a few thousand rows and their ops a few hundred thousand at most, all on one shard. The sync push is one transaction per batch.
- The pull is an index range on `(user_id, server_seq)` - the single index that matters.
- Search over task text is a per-user inverted index or a small external search index fed off the op log; it is a derived view and can be rebuilt.
- Snapshots: if a device is more than N ops behind, send a full snapshot at `server_seq` and let it resume from there instead of replaying a year of ops.

## 7. Edges worth naming
- **Recurring tasks**: the recurrence rule is stored on the task; completing it writes the next occurrence with a fresh id, so completion is never an update to a shared series row.
- **Natural language dates** are parsed client-side into a plain timestamp; the server stores only the timestamp.
- **Clock skew**: devices send `op_ts_client` for ordering within their own offline batch, but the server orders across devices.
- **Attachments** go to object storage; the op carries the object key, and upload happens before the op is pushed.

## 8. What the interviewer is listening for
- "Sync is an op log with client-generated ids and per-user server sequence numbers" - this is the whole answer.
- "Last-writer-wins per field by server order; OR-set for membership; tombstones outlive the offline window."
- "Reminders are their own rows bucketed by minute, not a query over tasks."
- "Shard by user; the pull is one index range; snapshots for devices that fell too far behind."
