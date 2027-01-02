# Design an LLM agent orchestration platform: the system design interview breakdown

**The prompt:** "A platform runs AI agents for 50,000 users. An agent calls an LLM several times per task, uses tools (search, code, databases), keeps memory across turns, and must not loop forever or burn unbounded money. Design it."

The interview is about **a stateful loop with an external, slow, non-deterministic dependency**, **cost as a first-class resource**, and **replayability for debugging**.

## 1. Clarify in one breath
- A **run** executes an agent for one goal: steps of (model call → tool call → observation) until it stops or hits a limit.
- A **step** is one model turn plus any tool executions it asks for; each step is recorded.
- A run is **long** (seconds to minutes), so it cannot live inside a web request - it is a job with a state machine and a stream of events to the user.
- Money, tokens and wall-clock are budgeted per run; exceeding any of them is a normal termination, not an error.

## 2. A run is a persisted state machine, not a function call
- `run(run_id, user_id, agent_version, status, budget, spent, step_count, created_at)` and `step(run_id, seq, model, prompt_ref, response_ref, tool_calls, tokens_in, tokens_out, cost, latency)`.
- Each worker transition is `UPDATE run SET status='running', lease_expires_at=... WHERE run_id=? AND status='queued'`. A heartbeat extends the lease; a dead worker's run is picked up by another and resumes from the last completed step - never restarts from scratch.
- The full message history is not rewritten each step: each step stores the new message(s) and the prompt is the ordered list of prior steps. A versioned prefix is what makes a run replayable after a model upgrade.

## 3. Streaming to the user while the job runs
- The worker appends events (`step_started, token_delta, tool_called, tool_result, run_finished`) to an events table or a log, and a per-run publisher fans them out over SSE/websocket.
- The user can disconnect and reconnect: the client sends `last_event_id` and the stream resumes from the log - exactly the pattern a chat UI needs.
- A 30-second run with a 3-second resume is a better product than a blocking request that times out at the proxy.

## 4. Tools are sandboxed, bounded, and timed out
- A tool descriptor holds: schema, timeout, max output size, whether it needs user approval, and whether it is idempotent.
- Tool execution happens in a sandbox (container or a restricted runtime) for anything that runs code - the model is untrusted input, so its generated code runs with no network and a CPU/memory cap.
- Outputs are truncated and summarised before going back into the prompt (a fact is never more than N tokens); the full output is stored and referenced by id so the transcript stays small and replayable.
- Approval gates: a tool marked `needs_approval` pauses the run in `waiting_approval` and resumes on a decision event - a persisted state, so waiting for a human does not hold a worker.

## 5. Budgets stop the runaway loop
- Before each step the worker checks: steps < max_steps, spent < budget, wall-clock < deadline. Exceeding any sets `status='budget_exhausted'` with a reason the UI can show.
- Token accounting per step is recorded with the model's price table version; cost is summed on the run row in the same transaction as the step insert.
- Parallel tool calls are allowed when the model emits several independent calls; they run concurrently with a total step deadline, and their results are joined into one observation message.

## 6. Memory is a retrieval problem, not a longer prompt
- Conversation memory = the last N turns verbatim, plus a summary of older turns, plus optional retrieval over a vector store scoped to `(user_id, agent_id)`. The prompt is assembled by a function `build_context(run, policy)` whose output is stored by reference, so a regression can be blamed on context or on the model.
- Memory writes happen after a run finishes (facts extracted into a per-user store); a memory item is editable and deletable by the user, which is also the privacy control.

## 7. Idempotency, retries, and replay
- Model calls retry on 429/5xx with jittered backoff, capped attempts; a retried call is a new attempt under the same `step.seq` with `attempt` recorded.
- Tool calls that are not idempotent take an idempotency key derived from `(run_id, seq, tool_name)` passed to the tool so a retry does not double-charge - the payment-agent classic.
- Replay: `(run_id, up_to_seq)` re-executes with recorded responses stubbed by default; live replay against a new model version writes a comparison, it does not overwrite the original run. That comparison is the only honest way to ship a prompt change.

## 8. Sharding and the boring parts
- Runs are partitioned by `user_id` (history and memory are per-user); the queue is a shared topic keyed by `run_id` so the same run is always on the same worker affinity.
- The hot table is `run` with an index on `(status, lease_expires_at)` for the reaper; `step` is append-only and grows fast - archive completed runs to object storage after 30 days, keep the transcript pointer.
- Model providers are abstracted behind a gateway that handles quotas, fallbacks to a second provider, and a per-tenant rate limit - the gateway is also where `tokens_in/out` is measured authoritatively.

## 9. What the interviewer is listening for
- "A run is a persisted state machine with a lease and a heartbeat; steps are append-only records."
- "Tool outputs are bounded and referenced by id; code runs in a sandbox because the model is untrusted input."
- "Budgets on steps, tokens and wall-clock are checked before each step and end the run cleanly."
- "Idempotency keys for side-effecting tools, replay stubs recorded responses, and prompt context is a versioned function."
