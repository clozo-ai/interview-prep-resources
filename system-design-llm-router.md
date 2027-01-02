# Design an LLM router: the system design interview breakdown

**The prompt:** "Your product calls several LLM providers. Design a router that sends each request to the right model, falls back when one is down or slow, and keeps cost under control without wrecking quality."

The interview is about **a policy layer over flaky external dependencies**, **measuring quality when you change models**, and **budgets as a first-class constraint**.

## 1. Clarify in one breath
- Input: a request with messages, an optional task type (chat, extraction, summarise, code), a quality tier (cheap/standard/premium), tenant and budget context.
- Output: the model's response, plus metadata (model used, tokens, cost, latency, fallback count).
- The router is on the hot path: it must be fast (single-digit ms of overhead) and must never make availability worse than calling one provider directly.

## 2. Routing policy
- A **policy** maps (task, tier, request features) to an ordered list of candidate models with limits. Features: prompt length, language, has tools, has images, tenant plan.
- Start with explicit rules per task: cheap model for classification and extraction, mid for chat, premium for hard reasoning and code. Add learned routing later (a classifier that predicts when the cheap model is good enough) only when you can evaluate it.
- Budget modes: per-tenant monthly budget, per-request max cost, and "cheap-first, escalate on low confidence" where the task allows a verification step (e.g. a schema check).

## 3. Providers, adapters and fallback
- One adapter per provider normalises request/response, streaming chunks, tool calls, token counts and error codes. The router speaks one internal format; adapters translate.
- Fallback order from the policy, skipped past providers on: timeout, 429, 5xx, context-length errors that can't be trimmed, content-policy refusals (with care, refusal differs by provider).
- **Circuit breaker per (provider, model):** open after a burst of failures, half-open probes, and a health flag from a synthetic canary request. Breakers are shared state so all router instances agree.
- Retries only where safe: idempotent requests can be retried on another provider; streaming requests that already emitted tokens cannot silently switch - either fail cleanly or continue only if the provider supports resume.

## 4. Streaming and latency
- Stream tokens through the router as they arrive; the first-token latency is what users feel. Hedge only for non-streaming calls if budgets allow (send to two, take the first good answer, cancel the other).
- Timeouts are per phase: time-to-first-token and total. A hung provider must be cut off, not waited on.
- Per-provider concurrency and rate limits are enforced in the router so one tenant cannot exhaust a shared quota.

## 5. Cost and quality measurement
- Log every call: `request_id, tenant, task, model, prompt_tokens, completion_tokens, cost, latency, ttft, status, fallback_from`. Costs from a price table versioned by date.
- Quality: sample responses and grade them (deterministic checks plus rubric judge), tracked per model and task. A model change is an experiment: a share of traffic on the candidate, compare on quality and cost before flipping the policy.
- Budgets enforced before the call (estimate) and settled after (actual); alerts at 80%, hard cut-off at 100% with an escalation path.

## 6. Failure modes
- All providers down: serve a cached or cheaper degraded answer where the product allows, and return a structured error with a retry hint. Never retry in a tight loop.
- Prompt changes change token counts and costs; version prompts alongside the policy.
- Provider deprecations: model ids are config, not code; keep an alias layer so a retired model maps to its successor.

## 7. Trade-offs to name
- **Rules vs learned routing:** rules are debuggable and predictable; learned routing needs an eval harness to trust.
- **Cheap-first with escalation vs best-first:** escalation doubles latency on hard requests but saves cost on easy ones.
- **Strict provider diversity vs best model:** spreading across providers for resilience caps quality per task - pick per task, not globally.

## What the interviewer listens for
- Policy as configuration with explicit task tiers and budgets.
- Adapters, streaming, per-phase timeouts and shared circuit breakers.
- Safe retry rules (only where a retry cannot duplicate output).
- Cost and quality logging with experiments before policy changes.

**One provider starts returning 200s with truncated JSON. Your error-rate breaker never opens. How do you detect it, and what does the router do for the next request?**
