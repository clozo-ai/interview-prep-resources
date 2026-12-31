# Processes vs threads: the interview answer that actually earns points

*Interview prep guide · Pillar 1 (hard concept, explained simply) + Pillar 2 (interview question breakdown).*

> Long-form version on Hashnode: https://sounak-bhattacharya.hashnode.dev/processes-vs-threads-the-interview-answer-that-actually-earns-points

---

Ask ten candidates "What's the difference between a process and a thread?" and nine give the textbook line: *a process has its own memory, threads share memory, threads are lighter.* That's correct, and it's also where most answers stop — which is why interviewers keep asking.

Here's the answer I'd want to hear, and the mental model behind it.

## The short version

- A **process** is a running program with its own address space, file descriptors, and OS-level identity. Isolation is the point: one process crashing usually cannot corrupt another's memory.
- A **thread** is a path of execution inside a process. Threads in the same process share the heap, globals and file descriptors, and each has its own stack, registers and program counter.
- Sharing makes threads cheap to create and talk to each other — and makes them dangerous. A bad write from one thread can take down the whole process.

## Why the distinction is really about isolation

The operating system doesn't schedule programs; it schedules threads. A thread is the unit of CPU scheduling, a process is the unit of resource ownership and protection. That split is why:

- Creating a thread is cheaper than creating a process: no new page table or address space by default (on Linux, `clone()` with shared flags rather than a full `fork()`).
- Killing a process frees everything it owned. Killing a thread can leave locks held and shared state half-updated.
- Two processes can still share memory on purpose — shared memory segments, memory-mapped files, pipes, sockets — but they opt in. Threads share by default.

## A concrete example

Say a service does two things: accepts requests and runs background jobs that call a flaky third-party API.

**Threads everywhere.** One process, thread pool. Shared connection state is easy. But an unhandled exception, a memory leak in a native library, or a segfault in one worker can bring down the whole server, in-flight requests included.

**Separate worker processes.** The web process and the job workers communicate through a queue (Redis, SQS, RabbitMQ). It costs a serialisation hop and a bit of latency, and buys containment: a poisoned job or a crash takes out one worker, the queue keeps the rest.

```python
# Processes: isolated state, explicit communication
from multiprocessing import Process, Queue

def worker(jobs, results):
    while True:
        job = jobs.get()
        if job is None:
            return
        results.put(job * 2)   # the only channel between processes

if __name__ == "__main__":
    jobs, results = Queue(), Queue()
    p = Process(target=worker, args=(jobs, results))
    p.start()
    jobs.put(21)
    print(results.get())        # 42
    jobs.put(None); p.join()
```

```python
# Threads: shared state, shared failure domain
import threading

counter = 0
lock = threading.Lock()

def bump():
    global counter
    with lock:                 # without this, increments race
        counter += 1

threads = [threading.Thread(target=bump) for _ in range(100)]
[t.start() for t in threads]; [t.join() for t in threads]
print(counter)  # 100 only because of the lock
```

(One caveat worth saying out loud in an interview: CPython's GIL means Python threads are great for I/O-bound work and won't give you true CPU parallelism in pure Python; use processes, `multiprocessing`, or native extensions for CPU-bound work.)

## Common mistakes

1. **"Threads are always faster."** Only when the work is I/O-bound or the cost of process startup dominates. CPU-bound thread work in Python can be slower than processes.
2. **"Threads share the stack."** No — each thread has its own stack; what's shared is the heap and globals.
3. **Forgetting synchronisation.** Shared counters, lazy initialisation, and "almost always single-threaded" assumptions are where races live.
4. **Ignoring the failure domain.** Interviewers listen for whether you think about what happens when one part dies.

## Why it matters in real systems

The choice shows up directly in architecture: a web tier that can hold state in memory (threads) vs. stateless web processes behind a queue (processes). It's the reason nginx uses one process per core with event loops, why Chrome isolates each tab in its own process, and why background job systems are separate processes by default.

## The takeaway

Processes give you isolation; threads give you cheap sharing. The senior-level answer isn't a definition — it's deciding which one you want, naming the trade-off (cost vs. fault containment), and showing where the boundary sits in code you've written.

## Follow-up questions interviewers ask next

- When would you choose shared memory over a message queue?
- What happens to locks if a thread dies holding one?
- How does a process pool like Python's `concurrent.futures.ProcessPoolExecutor` change your answer?
- Where does the GIL show up in a real code review?

## Sources

- Python docs: `threading`, `multiprocessing`, `concurrent.futures` (docs.python.org).
- Linux `clone(2)` / `fork(2)` man pages on shared vs. copied resources.

---

*Written with AI assistance and reviewed before publishing. Free 2,500+ real interview questions with worked answers: https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-03 — Interview Clozo is a realtime AI interview copilot for Mac and Windows: https://interview.clozo.ai/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-03*
