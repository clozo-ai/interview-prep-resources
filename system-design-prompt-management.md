# Design a prompt management system: the system design interview breakdown

**The prompt:** "A product team has hundreds of prompts used by LLM features across services. Design a system to store, version, test and roll out prompt changes safely."

The interview is about **prompts as code with data attached**, **rollouts and rollbacks that behave like deploys**, and **measuring changes on real traffic**.

## 1. Clarify in one breath
- Who: product engineers and prompt writers (non-engineers) edit; services fetch a prompt by name at runtime.
- What: prompt templates with variables, model settings, tools, and a version history. Every request logs which prompt version produced it.
- Safety: a bad prompt change must be visible, testable, rollbackable in minutes, and never take the feature down.

## 2. Data model
- `prompt(id, name, owner, description)`, `version(id, prompt_id, template, variables_schema, model_settings, labels, created_by, created_at, state)`.
- Versions are immutable; editing creates a new draft version. States: draft → candidate → labeled (prod) → archived.
- Labels are movable pointers: `prod` points to one version, `canary` to another, `staging` to another. Services ask for `name@prod` or `name@canary`; the fetch returns template and settings, cached with a TTL and an ETag.
- Rendering is server-side or in a small SDK: fill variables strictly against `variables_schema` (type, required, max length) so a missing variable fails at render, not mid-call.

## 3. Editing and review
- Editor with variable highlighting, preview against sample inputs, and side-by-side diff against the current prod version.
- Review: comments on a version, approvals by owner; for high-risk prompts require two approvals. Non-engineers can draft and propose; publishing follows the team's permission.
- Prompts with tools or structured outputs validate the response schema against examples in preview.

## 4. Testing before rollout
- A version can carry a test suite: input/expected pairs, schema checks, and rubric checks. Running the suite against a candidate produces a report with pass rate, token usage and latency versus the current prod version.
- Tests are run in CI on PR-like proposals and on demand; results are stored with the version so a release record shows what was tested.

## 5. Rollout on real traffic
- Canary: split traffic between `prod` and `canary` by percentage (per tenant/request hash, sticky so a conversation stays on one version). Compare quality samples, cost, latency, JSON validity, and error rate.
- Promotion moves the `prod` label to the candidate in one atomic pointer update; rollback moves it back. Both are audit-logged events.
- Because services cache prompts with a short TTL (and receive an invalidation event), a rollback takes effect within seconds, not on next deploy.

## 6. Observability and evaluation loop
- Every call logs `prompt_name, version_id, model, tokens, latency, output_schema_valid`; dashboards per prompt show version mix over time.
- Sample outputs into an evaluation queue; ratings and thumbs from users feed a dataset that becomes regression tests. A new version must not regress earlier failures.
- Alert on sudden drop in schema validity or spike in errors for a version after promotion.

## 7. Trade-offs to name
- **Fetch at runtime vs bundled in code:** runtime fetch lets non-engineers ship and roll back instantly; code bundling is faster and version-locked to the deploy - runtime fetch with caching is usually right for product prompts.
- **Central service vs files in each repo:** central gives shared ownership and analytics; local files are simpler for one team.
- **Hard variable schema vs loose templates:** strict schemas catch errors early but slow down experimentation.

## What the interviewer listens for
- Immutable versions with movable labels (`prod`, `canary`).
- Runtime fetch with cache and event-based invalidation for second-level rollback.
- Test suites against expected outputs and schemas attached to each version.
- Per-version logging and sampled evaluation feeding regression tests.

**A prompt canary looks fine on quality but triples token usage. How does your system surface that, and who decides whether to promote?**
