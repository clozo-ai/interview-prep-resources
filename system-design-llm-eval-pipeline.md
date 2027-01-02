# Design an LLM evaluation pipeline: the system design interview breakdown

**The prompt:** "A team ships prompt and model changes every week. They need an evaluation pipeline that runs a benchmark of 2,000 cases against each candidate, compares it to the last good version, and blocks a release if quality regresses. Design it."

The interview is about **making non-deterministic systems comparable**, **cost and time budgets for model calls**, and **a dataset that grows without leaking the test set**.

## 1. Clarify in one breath
- A run evaluates one candidate configuration (model, prompt version, decoding params, tools) against a fixed dataset with per-case grading rules.
- Grading is a mix of deterministic checks (exact match, JSON schema, unit tests), rubric judges, and a slice of human review.
- Fair comparison means the same dataset version, same seeds where supported, and reported confidence intervals - not just a single mean.

## 2. The dataset is versioned like code
- `dataset(id, version, case_ids, created_at, hash)`; `case(id, input, expected, grading_spec, tags, source)`.
- A run pins a dataset version. Adding a case creates a new version, so an old run can be reproduced exactly.
- Every case carries tags (topic, difficulty, language) so results can be reported per slice - a mean that hides a regression on one slice is the common failure.
- Keep a **held-out** set that is never used for prompt iteration, plus a growing regression set of real production failures. Separating them is what prevents overfitting the benchmark.

## 3. Execution is a fan-out with budgets
- `run(id, candidate_id, dataset_version, status, started_at, cost_cents, cache_hit_rate)`.
- Each case is an independent job: worker calls the model with the candidate config, stores the raw request/response (truncated safely) and the grading result.
- Idempotent per `(run_id, case_id)`: a retry overwrites the same row. Concurrency is capped per provider, with backoff on rate limits; the run's status is derived from completed cases.
- Response cache keyed by `(model, prompt_hash, params_hash, case_input_hash)` so a prompt change that only touches one section does not re-pay for unchanged cases.

## 4. Grading has layers
- **Deterministic first:** schema validation, exact or normalised match, unit tests, required-substring checks. Cheap, fast, explainable.
- **LLM judge** only where deterministic rules cannot decide: a rubric with a structured output (pass/fail plus reason), and a fixed judge model pinned per rubric version. Judge prompts are versioned; a judge change is a new rubric version, and the judge is validated against human labels on a calibration set.
- **Human review** samples across the score distribution, not just failures, to estimate judge agreement.

## 5. Comparing to the last good version
- The gate compares per-slice pass rates, not just overall: `delta = candidate - baseline`, with a bootstrap confidence interval; a regression is declared only when the interval excludes zero and the delta is beyond a minimum practical size.
- Report cost per case and p95 latency alongside quality; a candidate that is +1% quality at 3x cost is a decision, not a pass.
- Flaky cases (both pass and fail across repeated runs) are flagged with a repeat count and excluded from the gate until stabilised.

## 6. Wiring it into release
- A candidate is a commit-like record: prompt text hash, model id, params. CI triggers a run on every candidate; the release check reads the run summary and blocks when a gate fails.
- Runs are stored forever at the summary level and per-case results for a retention window; the raw responses can be archived to object storage.

## 7. Trade-offs to name
- **Full dataset on every PR vs smoke subset:** run a 100-case smoke set on PRs and the full set nightly and before release.
- **LLM judge vs human:** judges scale but drift; humans are ground truth but scarce - sample both.
- **Strict gates vs velocity:** gate on real regressions with confidence intervals, or the team learns to ignore the gate.

## What the interviewer listens for
- Dataset versioning and held-out separation.
- Idempotent case jobs with a response cache and cost tracking.
- Layered grading with a pinned, calibrated judge.
- Slice-level comparison with confidence intervals, and flakiness handled explicitly.

**Your candidate is +0.4% overall and -9% on the "long context" slice. Does the release gate block it, and what data in the run tells you?**
