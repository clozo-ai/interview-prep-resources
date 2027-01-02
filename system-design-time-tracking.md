# Design a time-tracking and timesheet tool: the system design interview breakdown

**The prompt:** "A consultancy of 5,000 people tracks hours against client projects. People start and stop timers, sometimes offline, and submit timesheets weekly for approval. Billing and payroll read the approved data. Design it."

The interview is about **small writes that must be exact**, **offline capture with a clean merge**, and **an approval workflow that freezes numbers**.

## 1. Clarify in one breath
- A **time entry** belongs to one person, one project (and task), with a start and end; imports from a timer are just entries with a source.
- A **timesheet** is the week: a set of entries frozen at submission, moving through `draft → submitted → approved / rejected`.
- **Approved is final**: billing and payroll read approved data, so approval must be a hard boundary, not a flag someone forgets.
- Offline is normal (on a plane, in a basement); the client is a capture device, the server is the record.

## 2. The entry: one row, idempotent by client id
- `time_entry(entry_id, user_id, project_id, task_id, started_at, ended_at, duration_seconds, notes, billable, source, status, created_at, updated_at)`.
- The client generates `entry_id` (UUID) when a timer starts. Stopping the timer is an update to that row; a retried "stop" is idempotent because the primary key already exists.
- **Never trust a client clock** for pay: store both the client's timestamps and the server's receipt time. Display the client's; if they differ by more than a few minutes, flag the entry for review rather than silently adjusting it.
- Shard by `user_id`: a person's entries and their timesheet live on one shard, so a weekly submit touches one shard.

## 3. Offline capture and merge
- The phone keeps a local queue of timer start/stop events and syncs on reconnect; each event has the client `entry_id` and a `client_seq`.
- Merge rules: same `entry_id` → last client event by `client_seq` wins while the entry is still in an open week; an entry that arrives after its week was approved goes into the next open period as `late` rather than reopening an approved week.
- Overlap policy is a product rule you must state: allow overlapping timers (people multitask) or forbid them — either way, detect overlap on write and warn, do not silently delete.
- A timer that never stops (user closed the laptop): cap at a configurable maximum (e.g. 12h) and mark the entry as "needs confirmation".

## 4. Week boundaries and timezones
- A timesheet week is defined in the **user's timezone** (or the company's, if the company says so — pick one and say why). The server derives the week from the stored timezone; the client never sends "week 42".
- A DST week has 167 or 169 hours: the timesheet's total sums per-entry durations (elapsed seconds), not wall-clock differences between week start and end, so DST does not invent or lose an hour.

## 5. Submission and approval: freeze the numbers
- Submitting a week writes a `timesheet(user_id, week_start, status='submitted', submitted_at, total_seconds, total_billable_seconds)` and freezes the entries (they point at the timesheet id; edits to a submitted week are rejected until rejected/reopened).
- The approver (a manager row: `approver_id`) sees submitted timesheets for their reports. Approve/reject is a conditional update `WHERE status='submitted'`; one winner on double-click.
- **Billing reads approved timesheets only**: `invoice_line` references `timesheet_id` and stores a snapshot of the totals, so a later correction (a reopened week) is a credit note, not a silent change to an already-invoiced number. That is the accounting-safe answer.
- Approval history is an append-only `timesheet_event` (submitted, approved, rejected, reopened, actor, reason) — who approved what and when is the audit.

## 6. Reporting: read models, not queries on the hot table
- "Hours this month by project" and "billable ratio" are aggregations: build a daily rollup `daily_hours(user_id, project_id, date, seconds)` updated by the same write that changes an entry (or by a stream from the entry change log).
- Reports read the rollup + current open week, never a scan over millions of entries. Rollups rebuilt from entries on demand if they drift.
- Approved data into payroll/billing is an export on a schedule (CSV or API), with a watermark so a re-run does not double-pay.

## 7. Edges worth naming
- **Shared/team entries** (a meeting charged to three people): one row per person, not one row with a split — simpler for approval and payroll.
- **Changing project codes**: entries reference a project id; the project is archived not deleted, so history stays legible.
- **Rounding rules** (billing in 15-minute increments): apply at the invoice snapshot, not to the stored entry, so the raw data stays honest.
- **Delegated approval** (approver on leave): a delegation row valid for a date range, evaluated at approval time.
- **Retention**: hours are payroll records — keep approved data for years, partitioned by year.

## 8. What the interviewer is listening for
- "The client creates the entry id; stop is an idempotent update, and offline events merge by client sequence."
- "Week boundaries are derived server-side in the user's timezone; durations are elapsed seconds so DST cannot create an hour."
- "Approval is a conditional update that freezes the week, and invoices snapshot the numbers."
- "Reports read daily rollups, not the entries table."
