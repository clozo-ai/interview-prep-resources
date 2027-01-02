# Design a CI build system: the system design interview breakdown

**The prompt:** "Design a CI service for a company with 5,000 repos: on every push run tests and builds in containers, report status back to GitHub, and never lose a job."

The interview is about **a queue with leases, worker pools that need clean isolation, and cache correctness — the thing that makes CI fast and occasionally wrong**.

## 1. Clarify in one breath
- Actors: developer (push → pipeline), repo (pipeline config), runner worker (ephemeral container/VM), artifact store, cache store, GitHub.
- Objects: `pipeline_run` (repo, commit sha, config version, status), `job` (dependencies, image, commands), `attempt` (worker, lease, logs), `artifact`, `cache_entry`.
- Targets: pick up a job within seconds of a push; a killed worker's job is retried elsewhere; logs stream live; the same commit produces the same result in the same environment.

## 2. Trigger, plan, enqueue
- A webhook payload (push/PR) is the trigger. Deduplicate events by `(repo, sha, event)`; a push with 5 commits is one run, not five. Cancel superseded runs on the same branch (`cancel-in-progress`) — CI's most expensive waste is testing a commit nobody will merge.
- The scheduler parses the pipeline config (versioned with the repo) into a DAG of jobs, evaluates `needs:` and branch filters, and enqueues ready jobs. Every job gets an idempotency key `(run_id, job_id, attempt)` so a retry does not double-report status.

## 3. Queue and workers
- Jobs sit in a queue message broker with a **lease/visibility timeout**: a worker pulls a job, renews a lease via heartbeat, and if the lease expires the job is redelivered (at-least-once). At-least-once plus idempotent artifacts is the honest guarantee; an attempt that finishes after being declared lost writes its artifact under the same key and the later write wins or is ignored via a version check.
- Runner isolation: a job runs in a **fresh container or microVM per job**, never on a shared long-lived host with the previous job's state. Untrusted PRs need stronger isolation (no host mounts, network egress filtered, secrets unavailable) than internal tests — say that, it is the security question hiding in CI.
- Worker pools are labelled by what they can run (linux/x86, arm, GPU, macOS). The scheduler assigns a job to a matching pool and **reserves** capacity; queue wait is a per-pool metric with an autoscaler that adds ephemeral workers on queue depth.

## 4. Caching — speed vs correctness
- Dependency caches are keyed by **hash of the lockfile** (plus OS/image), stored in an object store, and mounted/restored before the job, saved after. The key must include the image version — a cache shared across an image upgrade is the same lockfile but a different ABI. Poisoned or partial caches are real: write to a temp key then rename, or store a manifest as the commit point.
- Build artifacts (test reports, binaries, docker images) are stored content-addressed and uploaded at the end of the job, with the run's status posted as one comment/check rather than per-command. Logs stream to a log store with a stable URL per attempt.

## 5. DAG execution and failures
- Jobs whose `needs:` failed are skipped, not failed — the run status is computed from leaf jobs: any failure → failed; all skipped/success → success. A user-triggered retry reruns the failed subgraph, not the whole pipeline, and `if: always()`-style cleanup jobs run regardless.
- Flaky tests are a feature of scale: record per-test timing and pass history; surface top flaky tests per repo and allow a job to pass on retry with a visible "flaky" badge instead of a silent pass.

## 6. What the interview is really checking
- Failure semantics: lease-based at-least-once, idempotent status reporting, replayable logs.
- Isolation: ephemeral runners, PR security boundary.
- Caching: correctness key, partial-write guard.
- Cost: cancel superseded runs, autoscale on queue depth, cache hit ratio.
- Observability: queue wait vs run duration as separate metrics, per-test flakiness.

**Trade-offs to name:** shared long-lived runners (cheap, dirty) vs ephemeral microVM (clean, slower start); cache by lockfile (fast, stale ABI risk) vs no cache; retry everything vs retry failed subgraph; strong isolation for forks (secure, fewer capabilities).

## 7. Follow-up that separates candidates
"A runner dies mid-job and the job succeeds on retry 3 minutes later, but GitHub shows the status as failed for two runs." Answer: check-run updates are keyed by attempt and the run posts a single aggregated check-run updated with `checks: write` on each attempt with the newest `completed_at` winning; a duplicate stale attempt completing after the retry is rejected because the run's `attempt` counter is monotonic, and the status is derived from the current attempt only.

Full breakdown in the repo: `system-design-ci-build-system.md`.
