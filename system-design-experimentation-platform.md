# Design an experimentation (A/B testing) platform: the system design interview breakdown

**The prompt:** "Design a platform where product teams define an experiment, assign users to variants, log exposures and events, and get a trustworthy read on which variant won."

The interview is about **deterministic assignment**, **logging exposures exactly once**, and **statistics that do not fool the team**.

## 1. Clarify in one breath
- An experiment has variants, a target population, a start and end, and a primary metric.
- Assignment must be **deterministic and sticky**: the same user gets the same variant on every request, without a database lookup on the hot path.
- Output: exposure events, metric events, and a results view with confidence intervals.

## 2. Assignment
- Hash `(experiment_id, user_id)` (or `device_id` when not signed in) with a salt; map the hash space to variant buckets by weights. No shared state, no coordination — any service can assign in microseconds.
- Layering: experiments that must not interact share a layer and use disjoint bucket ranges, so a user can be in one experiment per layer but not two conflicting ones.
- Assignment is computed, not stored; storing the first assignment is only needed if weights change mid-flight, and then it is a cache with the hash as the default.

## 3. Targeting and config
- Targeting rules (country, plan, version) are evaluated before bucketing; the experiment config (variants, weights, rules, status) is versioned and pushed to an in-memory config service with a short refresh.
- A kill switch flips the experiment to control for everyone; the hash never changes, so no user is re-bucketed.

## 4. Exposure and metric logging
- The moment a user actually **sees** the variant, the client logs an exposure `(experiment, variant, user, timestamp)`. Log at first render, not at assignment, or analysis is full of users who never saw anything.
- Events go to a stream, are enriched with assignment, and land in the warehouse partitioned by date. Exposures are deduplicated per `(experiment, user)` for the first-exposure analysis.
- Client-side logs can be lost; server-side checks (a variant-specific config value echoed in requests) give a cross-check on exposure counts.

## 5. Analysis
- Compare metric per arm, with a pre-registered primary metric and a fixed horizon; sequential testing or a fixed sample size, declared before launch.
- Report the effect with a confidence interval and the sample ratio mismatch check (observed arm sizes vs expected weights) — SRM is the first thing to look at when a result looks too good.
- Guardrail metrics (latency, error rate, revenue) are checked alongside the win metric, and segment breakdowns are exploratory, flagged as such.

## 6. Trust and operations
- Assignment at the edge uses a cached config; if the config service is down, the SDK falls back to the last good config, then to control — never to a random variant.
- Every experiment has an owner, a hypothesis, and a decision log; a ramp schedule moves traffic 1% → 10% → 50% → 100% with the same buckets.

## 7. Trade-offs to name
- **Client-side vs server-side assignment:** server-side is authoritative and works for APIs; client-side enables UI experiments and product analytics but depends on the SDK being correct.
- **Fixed horizon vs always-valid statistics:** fixed horizon is simple and needs discipline; sequential methods let you peek but cost power.
- **Global holdout vs per-experiment control:** a holdout measures the platform's total effect; per-experiment controls are cleaner for individual decisions.

**The one line to land:** an experimentation platform is a hash function, an exposure log written once, and a statistical protocol that is agreed before the traffic is split.
