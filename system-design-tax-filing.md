# Design a tax filing platform: the system design interview breakdown

**The prompt:** "Design a self-serve tax filing platform. Millions of people fill in their income, deductions and documents, the platform computes their return, lets them pay or get a refund, and files electronically with the tax authority before the deadline."

The interview is about **a form engine with rules that change yearly, a calculation that must be exactly right, and a deadline that cannot be missed**.

## 1. Clarify in one breath
- Actors: taxpayer (fill forms, upload documents, e-file, pay), tax pro/helper (optional), the platform's rule engine, the tax authority's e-file endpoint (often slow, batched, with acks), payment processor for refunds/dues.
- Objects: `tax year`, `form` (schedules, W-2/1099 imports), `answer` (question id, value), `calculation` (intermediate lines), `return` (versioned draft + filed snapshot), `document`, `e-file submission` (id, status, ack code), `payment`.
- Targets: draft save anytime; calculation in seconds; e-file accepted before deadline; a filed return is immutable; audits show exactly what was submitted.

## 2. Forms as data, rules as a versioned rule set
- A tax year's forms and questions are data (question graph: id, type, help text, depends-on), so new years are a new data set, not code. Answers are stored per question id, keyed by (user, tax year, return).
- Calculations are a **DAG of lines** (each line is a formula over other lines or answers), versioned per tax year and per jurisdiction. Compute in dependency order; cache intermediate lines until an input changes. The DAG lets you show the user "line 22 = line 10 - line 11" and explain any number.
- Rules change mid-season (legislation, corrections): publish a new rule-set version and recompute open drafts; filed returns keep the rule version they were computed with. That is the single most important versioning decision.

## 3. Return lifecycle
- States: draft -> complete -> reviewed -> filed (immutable) -> accepted/rejected -> amended. A filed return stores the exact answers, calculation line values, rule version and a hash/Ack of the e-file payload.
- Autosave per answer with a per-field timestamp; multiple sessions are last-write-wins per field, with a conflict notice if two tabs edit the same field. Per-field writes keep conflicts tiny.
- Import: W-2/1099 PDF or bank feed parsed into answers with confidence flags; the user confirms each extracted number; the imported document stays attached as evidence.

## 4. E-filing pipeline and the deadline
- E-file is an async pipeline: validate against the schema, build payload, submit, then poll/receive acks (authority responses can take minutes to hours). Statuses come back as codes (accepted, rejected with error codes), stored as events on the submission.
- Rejections are user-actionable (e.g., AGI mismatch): show the code in plain language, open the exact field, and allow a resubmission that creates a new submission referencing the rejected one. Never edit a filed return in place.
- Deadline surge: filings concentrate in the last 72 hours. Queue submissions per authority with rate-limiting and retries; keep a "pending submission" state visible to the user so they know they filed even if the authority's ack is slow. The deadline is on **submission**, so record submit time server-side.
- Idempotency: each submission has a client-generated id; retries reuse it, so the authority and our system never double-file.

## 5. Payments and refunds
- Payment for dues: processor charges at filing, recorded as a payment event; refunds are usually sent by the authority, so the platform tracks the expected refund amount and date from the calculation and shows status from authority feeds.
- Reconcile: calculation line "amount due/refund" must equal what was filed; a nightly job reconciles filed snapshots against e-file acks and payments, flagging mismatches.

## 6. Scale, security and compliance
- Traffic shape: low most of the year, 100x in the last two weeks. Stateless app servers, read-heavy question/rule-set data cached, return drafts in a sharded relational DB, documents in object storage with signed URLs.
- Sensitive data (SSN, income): encrypt at rest per-tenant key, mask in logs, short-lived signed URLs, and access audited. Retention: keep filed returns per legal retention period, delete deleted drafts on policy.
- Calculations must be reproducible: store the inputs, rule version and line values so a tax authority letter months later can be answered with the exact numbers.

## 7. What the interview is really checking
- Forms as data, calculations as a versioned DAG of lines, rule-set versioning per tax year.
- Draft vs filed immutability and the exact audit snapshot.
- Async e-file with acks, reject codes, resubmission as a new submission, idempotent submission ids, deadline surge handling.
- Payment reconciliation between calculation, filing and acks.
- Scale shape and PII handling.

**Trade-offs to name:** compute-on-read DAG (always fresh; CPU) vs cached lines (fast; invalidation); store filed snapshot (auditable; storage) vs recompute (smaller; rule drift risk); per-field autosave (low conflicts; many writes) vs whole-form save (fewer writes; lost edits); client-side validation (instant feedback) vs server-only (one source of truth) - usually both, server is authoritative.

## 8. Follow-up that separates candidates
"The tax authority changes a deduction rule on April 10, and 400,000 users already have drafts; 20,000 already filed under the old rule." Answer: publish a new rule-set version; recompute open drafts and flag changed numbers for the user to confirm before filing; filed returns keep the old rule version and are not touched - if the authority requires an amended return, it is a new return linked to the original submission with the new rule version.

## 9. The 60-second summary
Forms and rule sets are versioned data per tax year; calculations are a DAG of lines cached per input change; returns move draft -> filed immutably with a stored snapshot of answers, lines, rule version and payload hash; e-filing is an idempotent async pipeline with ack events, clear rejection handling and resubmission; payments reconcile against the filed amount; the system is built stateless to absorb the deadline surge, with PII encrypted and access audited.
