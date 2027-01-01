# Design a feature flag service: the system design interview breakdown

**The prompt:** "Design a service that lets any team turn a feature on or off for any user, instantly, without a deploy."

The trap is treating it as a CRUD table. The interviewer wants to hear **evaluation latency, consistency of rules, targeting, and what happens when the flag service itself is down**.

## 1. Clarify in one breath
- One flag = a set of rules evaluated against a user context (id, email, country, plan, app version, custom attributes).
- Evaluation happens inside every request path of every product service: p99 budget **< 5ms**, and it must not make a product page fail.
- A flag change must reach every service in **seconds**, not minutes.
- Scale: 50k flags, 2M evaluations/sec at peak, changes are rare (hundreds per hour) — reads massively outnumber writes.

## 2. The data model and the evaluation engine
- A flag is an ordered list of **rules**, each with a condition and a rollout percentage; evaluation is first-match or a percentage bucket.
- **Deterministic bucketing:** hash(user_id + flag_key) → 0–100 bucket. Same user always lands on the same side, independent of the order flags are evaluated in. Never use a random number at request time.
- Two percentages: the **rollout** (what fraction of users see it) and the **exposure split** for experiments. Keeping them separate avoids the classic bug where raising rollout changes which of two variants a user sees.
- Evaluation must be a **pure function** of (flag config, user context) so it can be cached, unit-tested, and replayed from logs.

## 3. Getting rules to the edge fast
- Flag configs are small and read-heavy: push them to a **CDN / edge KV** and to each service's local cache, rather than calling a central service per request.
- Control plane: on change, write to the database, then **invalidate the CDN / publish an event** to subscribers (a keyed stream). Services keep an in-memory snapshot, refresh on event or every N seconds, whichever comes first.
- **Fail-safe defaults:** if a service cannot reach the flag store on boot, it falls back to the last known snapshot on disk; if there is no snapshot, every flag evaluates to its declared default. A flag service outage must never take the product down.
- Precompute a compact snapshot per environment; a service that only needs 20 flags can subscribe to just those.

## 4. Targeting, emergency switches and safety
- Targetable attributes (country, plan, app version) are passed in the context, not fetched by the evaluator — the evaluator must stay stateless and fast.
- **Emergency switch:** a flag with `override: true` beats all rules. Separate the emergency path from the experiment path so an experiment config mistake can't disable it.
- **Audit log:** every change records who, when, old value, new value, and a required reason — this is what you get asked about after an incident.
- **Approval on production changes:** four-eyes review on flags that gate a payment path or a migration; expiry dates on flags so stale ones get cleaned up.

## 5. Follow-ups you should expect
- *"How do you know a flag change didn't break anything?"* Per-flag metrics: evaluation latency, error rate by flag, and a comparison of a small first-wave rollout (1%) before the rest.
- *"What if two services evaluate the same flag differently?"* They run the same evaluator library over the same snapshot; version the evaluator and ship it with the SDK.
- *"Eventual consistency?"* Yes — a change can take seconds. Rules that need strict per-request consistency (e.g. one checkout) should read the user's assignment once and carry it through the request, not re-evaluate half-way.
- *"How do you avoid flag debt?"* Owner, expiry date, usage stats per flag, and an automatic report of flags at 0% or 100% for two weeks.

The answer that lands: push small configs to local caches, evaluate with deterministic hashing, fail safe to the last snapshot, audit every change, and treat flag hygiene as a product feature.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=feature-flags)*
