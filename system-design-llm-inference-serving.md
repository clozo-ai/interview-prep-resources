# Design an LLM inference serving system: the system design interview breakdown

**The prompt:** "Design the system that serves an LLM to an app: requests come in, text streams back, the GPU is shared by everyone."

This separates people who have deployed a model from people who have only called an API. The interviewer wants **batching, streaming, memory, and what happens when the queue is full**.

## 1. Clarify in one breath
- Requests arrive as prompts of 100–8,000 tokens, each needing a streamed response of 100–2,000 tokens.
- p50 time-to-first-token under ~500ms; a request may wait in a queue, but should not time out silently.
- GPUs are the scarcest resource: a model is loaded on N replicas, each with a fixed KV-cache budget.
- Failures are partial: the stream can drop mid-answer, and the client must be able to resume or retry.

## 2. The request path
1. **Gateway:** auth, per-tenant rate limit, prompt validation (max tokens), a request id. Returns a stream id immediately.
2. **Queue / scheduler:** requests wait in per-priority queues; the scheduler batches whatever is ready. **Continuous batching** — new requests join a running batch at the next token step, instead of waiting for the slowest sequence to finish.
3. **Model server:** paged KV-cache (blocks allocated per sequence, freed on completion), prefill of the prompt then decode token by token.
4. **Stream back:** Server-Sent Events or WebSocket, token by token; the stream is resumable from the last token index.

## 3. Memory is the real constraint
- KV-cache size grows with sequence length × batch size. Budget it explicitly: N blocks per GPU; admit a request only if there is room for prompt + expected output, and **evict or preempt** a running sequence (recompute later) when the budget is full.
- Do not admit unboundedly: a scheduler that over-admits causes thrashing where every request gets slower.
- Group by model and by length bucket where your server needs it; never let one 8k-token prompt block 1k-token prompts for a full decode.

## 4. Queues, timeouts and back-pressure
- **Queue with a deadline:** a request that cannot start within its SLO is rejected fast with 429 + Retry-After, not held until the client gives up. Live chat has a short deadline; batch jobs have long ones.
- Per-tenant concurrency caps so one customer cannot saturate the GPUs.
- If a GPU replica dies mid-stream, the request is retried on another replica from the start (idempotent by request id), and the client gets an error event on the stream, not a hang.

## 5. Caching and cost
- **Prompt cache (prefix cache):** a shared system prompt is prefilled once and reused across requests — same prefix, same KV blocks.
- Exact-match response cache for repeated questions is fine for FAQ traffic, keyed by (model, prompt hash, params).
- Track **tokens/s per GPU** and queue wait as the two health metrics; cost per 1k tokens is a product decision that follows directly.

## 6. Follow-ups you should expect
- *"How do you cut time-to-first-token?"* Smaller prefill (shorter prompts), chunked prefill so a long prompt doesn't stall decode, and a priority scheduler for interactive traffic over batch.
- *"How do you scale out?"* Stateless gateway + scheduler in front of replicas; add replicas by model; route by model and by current queue depth (least-loaded).
- *"What about a long-output request starving others?"* Token-budget fairness: cap tokens per step per sequence / round-robin decode among active sequences.
- *"How do you upgrade the model without downtime?"* Blue/green replicas: warm the new version, shift traffic, keep the old one for in-flight streams to finish.
- *"What if the stream drops?"* Resume from last acked token index; if the server can no longer resume (evicted), retry from scratch on another replica with the same request id.

The answer that lands: a gateway that streams, a scheduler that does continuous batching with an explicit KV-cache budget, deadlines and 429 back-pressure instead of unbounded queues, prefix caching for shared prompts, and least-loaded routing across replicas.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=llm-serving)*
