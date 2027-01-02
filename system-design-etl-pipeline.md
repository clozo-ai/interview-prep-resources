# Design an ETL / data pipeline orchestrator: the system design interview breakdown

**The prompt:** "A company runs 4,000 data pipelines over 30,000 tables. Each pipeline is a DAG of tasks. Jobs run hourly and daily, must be backfilled for a year, and a failed task must retry without duplicating output. Design it."

The interview is about **scheduling as data**, **idempotent tasks keyed by a time interval**, and **backfills that do not collide with live runs**.

## 1. Clarify in one breath
- A **DAG** is a set of tasks with dependencies, a schedule, and a catch-up policy.
- A **run** is one DAG instance for one logical interval `(dag_id, logical_date)`.
- A **task instance** is `(dag_id, task_id, logical_date, try_number)` with a state: scheduled, queued, running, success, failed, skipped, up_for_retry.
- Output data is partitioned by `logical_date`, which is what makes reruns and backfills safe.

## 2. The scheduler is a loop over a small state table
- The scheduler scans for DAGs whose next `logical_date` is due: `WHERE next_run_at <= now()` on a small table, and creates a run plus its task instances in one transaction.
- Uniqueness is `(dag_id, logical_date)` - a scheduler restart or a second scheduler cannot create two runs for the same interval. Elect one active scheduler with a lease row (heartbeat + expiry), others stand by.
- Task readiness: a task instance is ready when all upstream task instances for the same `logical_date` are `success` (or `skipped`, per trigger rule). Readiness is computed from the state table, not from callbacks - so a crash never strands a DAG.

## 3. The queue is the scheduler's output, and workers are stateless
- Ready task instances are pushed to a queue keyed by pool (a named concurrency bucket). Workers pull, set `running` with a lease, heartbeat every 30s, and on a lost heartbeat the scheduler marks the task `failed` and requeues it.
- Concurrency limits are per pool and per DAG: "max 8 tasks in the warehouse pool", so a big backfill cannot starve the hourly production runs.
- Workers are stateless processes with access to the task code; the state lives in the database, so a worker can die at any moment.

## 4. Retries are the same task instance, not a new one
- `try_number` increments on retry; the task instance row is the same `(dag_id, task_id, logical_date)`.
- Retry policy: max attempts, exponential backoff with a cap, and a `retry_exponential_backoff` flag per task. A retry is scheduled as `WHERE state='up_for_retry' AND retry_at <= now()`.
- A task that fails after its attempts marks downstream as `upstream_failed` - a distinct state from `failed`, so an operator knows the difference between "this broke" and "it never got a chance".

## 5. Idempotency is the operator's contract
- Every task writes to a partition named after `logical_date`, and writes are overwrite-partition or merge on a key. That is what makes a rerun safe and a backfill possible.
- The orchestrator cannot enforce idempotency, but it can check it: after a success, a lightweight sensor can assert row counts or a checksum for the partition.
- Exactly-once end to end is a fiction; "at-least-once execution over idempotent, partitioned writes" is the sentence to say.

## 6. Backfills and catch-up
- A backfill is an explicit request `(dag_id, from_date, to_date, concurrency)` that creates runs for every logical date in the range, flagged `backfill_id`.
- Backfill runs use a separate pool slice or lower priority so they never delay live runs; the flag lets you clear, pause or kill a whole backfill in one statement.
- Clear/rerun: clearing a task instance sets it and its downstream to `scheduled` (optionally only downstream that already succeeded) and bumps a generation counter, so a worker finishing the old attempt cannot write success over the cleared state: `UPDATE ... WHERE state='running' AND generation = ?`.

## 7. The UI reads a derived view
- The DAG grid (state per task per date) for a 30-day window is one query on `(dag_id, logical_date, task_id)` - a few thousand rows, cached per DAG for a few seconds.
- Logs live in object storage per task attempt; the UI streams a link, not bytes through the API. Task duration history and SLA misses come from a stream off the state changes into a warehouse.

## 8. What the interviewer is listening for
- "Uniqueness on `(dag_id, logical_date)` plus a scheduler lease - restarts cannot duplicate runs."
- "Readiness computed from the state table so a crash never loses a DAG; worker leases with heartbeats and requeue."
- "Retry is the same task instance with a try number; a generation counter blocks a stale worker from overwriting a cleared state."
- "Backfills are ordinary runs flagged by backfill id in a separate pool; idempotency comes from logical-date partitioning."
