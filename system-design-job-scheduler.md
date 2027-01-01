# Design a distributed job scheduler (cron at scale): the system design interview breakdown

"Cron on one machine" is where most candidates stop. The interview question is what happens when there are ten thousand machines, a job that must run once and only once, and a job that takes longer than its interval.

## 1. Clarify the job

- **What kinds of jobs:** one-off delayed tasks (send this email in 24 h), recurring jobs (every 5 minutes, every night at 2 a.m.), or both.
- **Delivery guarantee:** at-least-once is the honest default. Ask whether exactly-once is required - and say that it is really "at-least-once plus an idempotent handler".
- **Scale:** jobs per second, max concurrent jobs, max runtime. A job that runs for six hours is a different system from a 200 ms task.
- **Time zones and DST:** recurring schedules need a timezone attached; say it out loud before the interviewer asks.

## 2. The first sentence that earns points

Say out loud: "A scheduler is a durable store of next-run times, a dispatcher that atomically claims due jobs and puts them on a queue, and workers that ack, retry or dead-letter; exactly-once is achieved by making the job idempotent, not by the scheduler."

## 3. The data model

- Job definition: id, schedule (cron expression or interval), timezone, next_run_at, payload, retry policy, timeout.
- One row per job with an index on next_run_at. A dispatcher polls: "select due jobs where next_run_at <= now() order by next_run_at limit N for update skip locked".
- `SKIP LOCKED` is the sentence interviewers want: it lets many dispatchers claim different rows without blocking each other.
- On claim, write a run record (job_id, attempt, started_at, status) and advance next_run_at in the same transaction.

## 4. Dispatch and execution

- The dispatcher puts the run on a queue (SQS, Kafka, Redis stream) and workers consume it. Workers are stateless and horizontally scaled.
- **Leases, not locks:** a claimed job has a lease TTL; a worker heartbeats while it runs. If it dies, the lease expires and the job is re-dispatched (at-least-once).
- **Timeouts:** a hard timeout per run, then a kill and a retry with backoff.
- **Retries and dead-letter:** exponential backoff with jitter, a max attempt count, then a dead-letter queue with an alert. Never retry a poison job forever.

## 5. The hard parts to raise unprompted

- **A job slower than its interval:** skip, queue, or allow overlap. State a per-job policy (`concurrency: 1` with skip-if-running) instead of leaving it undefined.
- **Thundering herd:** every nightly job at 00:00. Add jitter to the schedule, or spread the cron minute across the fleet.
- **Exactly-once:** delayed duplicate delivery is unavoidable, so the handler must be idempotent: a dedupe key (job_id + scheduled_time) checked in the same transaction as the side effect.
- **Clock skew:** do not trust worker clocks for scheduling; only the dispatcher's clock decides what is due, with NTP-synced hosts.
- **Backfills and missed runs:** if the scheduler was down at 2 a.m., do you run the missed job late or skip it? The answer belongs in the job definition.

## 6. Failure modes to name unprompted

- Dispatcher dies mid-claim: transaction rollback, or the lease expires.
- Queue is down: the dispatcher retries; the due index means nothing is lost, only late.
- Worker fleet saturates: queue depth and lag alert; shed low-priority jobs rather than delaying every nightly batch.
- Store growth: run history is partitioned by day and expired on a retention policy.

## 7. Numbers to carry in

A single relational store easily handles a few thousand claims a second with SKIP LOCKED; if you are at tens of thousands, shard by job id or move the due index to a time-bucketed store. Say "roughly" and pick one.

## 8. Trade-offs to close with

Durability versus latency: polling a store every second is simple and slightly late; a timer wheel in memory is precise and loses state on crash. Choose durable and say you accept a second of lateness.

Follow-ups to expect: "how do you run a job exactly once across regions" (a leader per shard, fencing tokens on the lease), "how do you schedule 1 million one-off timers" (a timing wheel plus a durable store for overflow), and "how do you test it" (fire a job with a fake clock, kill a worker mid-run, assert exactly one side effect).

Practise this one out loud with a timer. If you want to check your answer against the follow-ups an interviewer actually asks, the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the breakdowns, and Interview Clozo is the real-time AI interview copilot for Mac and Windows that maintains this repository.
