# Design a GPU cluster scheduler: the system design interview breakdown

**The prompt:** "Design the job scheduler for an internal GPU cluster: training and inference jobs, users submit jobs with a priority and a time limit, GPUs are heterogeneous (A100/H100), and nobody should wait forever."

The interview is about **multi-resource scheduling (GPU + CPU + memory + topology) and fairness under contention** — the classic cluster-scheduling problem with an expensive new resource.

## 1. Clarify in one breath
- Actors: user, job (image, command, resource request, priority, time limit, gang size), node (8 GPUs, NUMA, NVLink topology), queue/quota.
- Objects: `node`, `gpu` (model, memory, health), `job`, `job_attempt`, `reservation`, `quota` (per team, per priority class).
- Targets: a queued job starts within an acceptable wait per priority; no GPU left idle when a matching job is waiting; preemption frees GPUs for higher priority; a node dying mid-job loses at most the checkpoint interval.

## 2. Resources and topology
- The unit is a **GPU slot**, with attributes (model, memory, MIG slice) and a placement constraint: a job asking for 8 GPUs usually wants them on the same node over NVLink, not spread across hosts. Treat `(node, gpu_set)` as the schedulable unit and check topology at match time.
- Jobs are **gangs**: a distributed job needs N pods on M nodes, all or nothing. Reserve all resources atomically, or the classic deadlock happens (job A holds 3 of 4 nodes, job B holds 3 of 4).

## 3. Queues, priorities and fairness
- Priority classes: interactive inference (preemptible, short), training (long, checkpointable), batch (lowest, backfill). Each class has a queue; a strict priority order with **fair-share within a class** (per team quota, and a decayed historical usage so a team that just trained a huge model yields next time).
- **Backfill** is the scheduling trick worth naming: a small job that fits in the free capacity may run ahead of a large queued job if it is guaranteed to finish before that job could start (using the large job's estimated start time), so GPUs are never idle waiting for the right-sized job.
- Starvation guard: ageing — a job's effective priority rises with wait time, and a maximum wait is a metric that pages the cluster owner.

## 4. Preemption and checkpointing
- Preempt when a high-priority job needs GPUs held by a lower class: signal the pod (SIGTERM), grace period to save a checkpoint, requeue at the front of its class. Jobs must be checkpointable to be preemptible — say that in the design, and don't preempt non-checkpointable jobs or you burn hours of training.
- Where does the checkpoint go: a shared, fast filesystem or object store, with `latest` pointer; on restart the scheduler prefers a node with the checkpoint cached locally, but never relies on it.

## 5. Health and failure handling
- Node health: periodic GPU checks (nvidia-smi, ECC errors, a small dry-run kernel), and failure detected from the job side (NCCL errors) triggers draining the node and re-queueing the gang from the last checkpoint. A node with a failing GPU should stop accepting jobs before it silently corrupts a run.
- The scheduler runs as leader-elect (one active scheduler, hot standby) with state in a compact consistent store (etcd-like) so a scheduler restart does not lose reservations; the API server is separate from the scheduler loop.

**Trade-offs to name:** strict priority (predictable, starves low) vs fair-share (healthy, less predictable); gang scheduling (no deadlock) vs relaxed (higher utilisation); preemption (respects priority, loses progress) vs queuing; topology-aware placement (fast training) vs utilisation.

## 6. Follow-up that separates candidates
"A training job asks for 8 H100s, the cluster has 8 free H100s but split 4+4 on two nodes, and a small job keeps taking single slots." Answer: the gang reservation is placed atomically once a node (or NVLink domain) has enough slots; the placement algorithm reserves both nodes for the 8-GPU job before releasing them to the small job, and backfill only uses capacity the reservation cannot consume before its start time.

Full breakdown in the repo: `system-design-gpu-cluster-scheduler.md`.
