# Design a durable workflow engine: the system design interview breakdown

**The prompt:** "Design a workflow engine like Temporal: developers write code with steps that call external services, and the engine guarantees each step runs exactly once, survives crashes, and retries with backoff."

The interview is about **deterministic replay as the mechanism for durability**, and **the boundaries at which state is checkpointed**.

## 1. Clarify in one breath
- Actors: developer (writes workflows), worker (executes code), engine (stores history, makes decisions), client (starts/signals workflows).
- Objects: `workflow_execution` (id, type, status, input), `event_history` (append-only: started, activity scheduled, activity completed, timer fired, signal received), `task_queue` (long-polled by workers), `timer`.
- Targets: a workflow survives any crash and resumes at the last completed step; an activity is retried per policy (attempts, backoff, timeout); a workflow can sleep for days without holding a worker; at-least-once execution with idempotency keys so an activity's effect is effectively once.

## 2. Deterministic replay — the core idea
- The workflow function is **deterministic code**: it reads only inputs and results already recorded in the history. The engine replays the whole function from the beginning against the history on every decision; when it reaches a step with no recorded result, it schedules that step and stops.
- That is why non-determinism is banned inside workflow code (random, now(), direct calls): use engine-provided `workflow.now()`, IDs from the history. This is the single concept to explain first — the candidate who says "we just store a row per step" has not understood why versions of workflow code must remain replayable.
- Each decision cycle is short: replay, then emit at most one command per step (schedule activity, start timer, complete). Commands are written to history **before** they are sent, so a crash after sending cannot lose the fact that they were scheduled.

## 3. Activities and at-least-once
- An activity task is handed to a worker via a queue with a **lease** (lock + visibility timeout). If the worker crashes or the lease expires, the task is redelivered. The engine therefore guarantees at-least-once, so an activity must be idempotent or take an idempotency key `(workflow_id, activity_index, attempt)` that the downstream service dedupes.
- Retry policy is per-activity: initial interval, backoff coefficient, max attempts, max interval, non-retryable error types. Timeouts are three separate things: schedule-to-start, start-to-close, heartbeat — a heartbeat timeout catches a hung activity earlier than start-to-close.

## 4. Timers and signals
- Sleeping in a workflow creates a **durable timer**: a row in a timer table with `fire_at`; a timer service ticks every second, pulls due timers, and appends a TimerFired event. Days-long sleeps cost nothing while waiting.
- External events (webhook, approval, user action) arrive as **signals** appended to the workflow's history; the replayed workflow blocks on `await signal` and receives them in order. This is how "wait for the customer to confirm, or 3 days, whichever first" becomes a few lines.
- The engine must support cancellation and timeouts as events too: a cancelled workflow's history records it so replay is consistent.

## 5. Scaling and sharding
- Each workflow execution is a single-threaded **shard**: the history is append-only, ordered by event id, and only one engine node owns a shard at a time (ownership via a lease in the metadata store). History size is capped (e.g. 50k events) and long histories are continued into a new run with the checkpoint.
- Task queues decouple execution from the owner: the shard's matching service pushes activity tasks to a queue that any worker can long-poll. Workers are stateless and can be many; the engine nodes scale with partitions.
- Hot workflows (millions of tiny ones) get batched appends; large histories get rolled up into snapshots so replay does not take seconds.

## 6. Visibility and the operator story
- A query API over events gives the UI a timeline: which activity ran, on which worker, how long, how many retries, last error. Stuck workflows are found by age of the current event — an operator can retry, reset or terminate (which is just appending an event, so replay stays deterministic).
- Consistency: search index is eventually consistent (built from the event stream); the source of truth is the history store, so a stale index never loses a workflow.

**Trade-offs to name:** deterministic replay (durable, arbitrary code) vs explicit state machines (simpler engine, more boilerplate); at-least-once (simple) vs exactly-once (needs idempotency anyway); history per workflow (audit, replay cost) vs snapshots (fast replay, extra storage); single owner per shard (ordering) vs throughput.

## 7. Follow-up that separates candidates
"A worker completes an activity, the engine records the result, and the worker's acknowledgement is lost." Answer: the task is redelivered by lease expiry, the worker runs it again, the idempotency key dedupes the side effect, and the engine ignores the duplicate completion because the event history already has one for that activity index — the workflow continues exactly once at the workflow level.

Full breakdown in the repo: `system-design-workflow-orchestration.md`.
