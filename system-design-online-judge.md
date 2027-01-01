# Design an online judge (LeetCode-style code runner): the system design interview breakdown

**The prompt:** "Design the system that runs a user's code against hidden test cases and returns Accepted or Wrong Answer. Thousands of submissions an hour, hundreds of languages, and the code you run is written by strangers."

The interview is about running untrusted code safely, and about the difference between "fast enough" and "it passed".

## 1. Clarify in one breath
- Submission = source code + language + problem id. Output: a verdict per test (AC, WA, TLE, MLE, RE, CE), runtime and memory for the slowest test.
- Test cases are hidden from the user, and one user's code must not see another's tests or affect another's run.
- Peak: contest night, e.g. 10k submissions in 10 minutes; normal load much lower.
- A result within a few seconds is expected; compiling and running the full hidden set can be the slow part.

## 2. The shape that survives the follow-ups
**API → queue → sandbox workers → verdict.** The API stores the submission (`pending`), pushes `{submission_id}` to a queue partitioned by language, and returns immediately; the client polls status or subscribes over WebSocket. Workers pull, compile, run, grade, and write the verdict plus a per-test summary.

**Isolation is a sandbox per run, not a process.** Use a container per submission (gVisor or Firecracker microVM for stronger isolation), with:
- no network (except nothing at all — input arrives on stdin),
- read-only root filesystem + a small writable tmpfs,
- its own PID/UTC/IPC namespace,
- cgroup limits on memory (say 256 MB) and CPU time, `pids.max` to stop fork bombs,
- seccomp profile, run as an unprivileged user, drop capabilities.
Say "a container is a boundary only if the kernel is shared safely — gVisor/Firecracker is the next step up", and name the old trick (setrlimit + seccomp on a bare host) as fragile.

**Compilation is a separate, cheaper step** with its own timeout (e.g. 10 s) and memory cap; a compile error is a verdict (`CE`), not a failed run. Cache the compiled artifact per submission (not across users — source differs).

**Test data stays on the worker.** Either mount the hidden test files read-only only for the run, or stream via stdin from the judge host. Don't ship hidden tests to the client or put them in a public bucket. Run each test in a fresh instance of the program (or one process reading cases sequentially — cheaper for many small cases; isolate the whole run so a crash still grades earlier tests). Stop at the first failing test in ordinary mode; in practice/contest mode grade all or until a "hack" catches it.

**Verdict rules** — state them explicitly, they are the spec: wrong answer = output differs after trimming trailing whitespace per line; TLE = wall or CPU beyond the limit; MLE = peak RSS beyond the limit (read from cgroup memory.peak, not from `ru_maxrss` guesses); RE = non-zero exit or signal; OLE = output too large (cap stdout, e.g. 16 MB).

## 3. The hard parts the interviewer is looking for
- **Measuring time and memory honestly.** A warm sandbox is faster; a cold microVM startup is slower. Start the clock at the program's first instruction and stop it at exit; report the maximum over the tests. Do not let the oracle choose its own verdict from a concurrent commit — the worker reads from its own namespace.
- **Escaping the sandbox.** Strangers' code will: allocate until OOM, `fork()` in a loop, write gigabytes to stdout, sleep forever, read `/proc`, try to hit the network. Every one of those needs a cap, and every cap needs a verdict ("Ran out of memory" vs "Output limit exceeded") so the user knows what happened.
- **Idempotency and crash recovery.** A worker dying mid-run must not leave the submission `running` forever. Lease submissions from the queue with a visibility timeout; a reaper re-queues anything `running` too long (the user just waits longer; one re-roll is fine). Store the verdict once, with `ON CONFLICT` on `submission_id`.
- **Hot queue, cold spikes.** Contest night floods the queue. Autoscale workers from queue depth (seconds, not minutes); keep a warm pool of sandbox images; give contests their own priority lane so a single contest doesn't starve the practice queue.
- **Anti-cheat.** Rate-limit submissions per user (e.g. 1 per 2 s), and note the classic attack: a user submits code that prints the expected answers if they can hardcode them — that's why hidden tests and "hack" submissions in contests exist. Don't over-engineer; mention it.
- **Rejudge.** When a test is added or a bug is found, re-run all submissions for a problem as a bulk job with a `rejudge` flag; keep the previous verdict for the contest standings.
- **Leaderboard**, if asked: store best per (user, problem) and per (contest, user); standings are computed periodically, not on every submission.

## 4. Follow-ups to be ready for
- *"How do you support 200 languages?"* — One sandbox interface, many images (language → image + compile cmd + run cmd in config). A new language is a config row and an image, not a code change.
- *"How long does a submission take?"* — Typical: compile < 1 s + tests seconds; show the user the queue position when the pool is busy.
- *"What if the program prints the answer for the first test but hangs on the second?"* — Per-test timeout: the run is killed, the test is TLE, earlier tests keep their results.
- *"How do you compare floating-point output?"* — A special-judge per problem that can accept tolerance or any valid answer; state that most problems use a simple token comparison.
- *"What about the user's code reading a file instead of stdin?"* — Keep a read-only working directory with the input file(s) and allow both; cap file reads to the sandbox fs.

## 5. What to say first
"Submissions go on a queue to a pool of workers. Each run is a microVM/container with no network, a read-only fs, and cgroup limits on memory, CPU and pids; compile and run are separate steps with their own timeouts. The verdict is WHICH test failed and why — WA, TLE, MLE, RE, CE, OLE — written idempotently against the submission id, with leases so a dead worker doesn't strand it. Test data never leaves the worker."
