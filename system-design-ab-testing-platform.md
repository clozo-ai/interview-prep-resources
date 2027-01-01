# Design an A/B testing platform: the system design interview breakdown

**The prompt:** "Design a platform that lets product teams run A/B experiments: assign users, log events, and report which variant wins."

The trap is describing a flag service. The interviewer wants **assignment stability**, **metric correctness**, and the statistics that decide a launch.

## 1. Clarify in one breath
- Scale: 100 experiments running at once, 50M users, 200k events/s.
- Who assigns? The client SDK (server-side decision) — assignment must be deterministic and sticky.
- Metrics: conversion rate, revenue per user, retention; guardrail metrics that must not drop.
- Latency budget: assignment call < 10ms p99, in-process if possible.

## 2. Assignment — the core of the answer
- Assignment is **hash(experiment_id + user_id) → bucket 0..9999**. Same user, same experiment → same bucket, forever, with no storage.
- Store the experiment config (variants, traffic split, salt, targeting rules) in a config service, cached in the SDK with a short TTL.
- **Targeting** (country, plan, app version) is evaluated *before* hashing, so changing targeting does not reshuffle buckets for users who still qualify.
- **Mutual exclusion / layers:** experiments in the same layer share the bucket space so a user never sees two conflicting changes; different layers hash with different salts and can overlap.
- **Sticky override:** a table of explicit assignments for QA and for users who must not move; the hash is the default, not the only source.

## 3. Event logging and the metric pipeline
1. SDK logs an exposure event the first time a user is assigned a variant — **without exposures you cannot compute a clean denominator**.
2. Events go to a queue → stream processor (Flink/Kafka Streams) → join exposure + outcome events by `user_id` within the experiment window → aggregate per (experiment, variant, metric).
3. Batch job nightly recomputes the same numbers from the warehouse; the streaming numbers are for "peek" only.
4. **Late and duplicate events:** dedupe by `event_id`, accept events up to N days late with a watermark, and recompute the affected windows.

## 4. Statistics — what the interviewer listens for
- Use a **two-sided test with a pre-registered primary metric**, fixed sample size or a sequential test with alpha-spending; do not "peek and stop" without one.
- **Sample ratio mismatch (SRM)** check: if 50/50 traffic yields 51/49 with a huge N, assignment or logging is broken — flag the experiment before trusting the result.
- Report confidence intervals, not just p-values; and segment results (new vs returning) as exploratory, not primary.
- **Novelty and primacy effects:** look at the metric curve over time; a 2-week experiment can be dominated by week-one behaviour.

## 5. Scale and the parts people forget
- **Config propagation:** push configs, don't poll; version them so a bad experiment can be killed in seconds.
- **Kill switch** per experiment that forces everyone to control, independent of the config rollout.
- **Interaction effects:** two experiments both moving checkout can contaminate each other — detect by checking whether a user is in both and analysing the overlap.
- **Metric definitions as code** in one place, versioned, so every experiment is judged by the same definition.

## 6. Follow-ups you should expect
- *"How do you stop a user from flipping variants?"* Hashing is deterministic on `user_id`; for logged-out users hash on a sticky cookie or device id.
- *"How do you run an experiment on a subset only?"* Targeting filter before hashing, recorded in the exposure event so analysis can restrict to the eligible population.
- *"What if the experiment hurts revenue?"* Guardrail metric with automatic stop or an alert to the owner; kill switch is one call.
- *"How do you handle a metric that is heavily skewed?"* Use a variance-reduced estimator (CUPED) or a capped/winsorised metric, and say so before the test.

The answer that lands: hash-based sticky assignment, exposure-anchored metrics, an SRM check, and a kill switch.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=ab-testing)*
