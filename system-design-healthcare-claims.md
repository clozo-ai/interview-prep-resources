# Design a health insurance claims system: the system design interview breakdown

**The prompt:** "Design claims processing for a health insurer: a clinic submits a claim for a visit with procedure codes, the system checks eligibility and rules, pays or denies it, and the member can see what was covered. 2 million claims a day, disputes must be auditable."

The interview is about **a rules-heavy workflow where idempotency, versioning and auditability matter more than raw scale**.

## 1. Clarify in one breath
- Actors: clinic (provider), member, payer (us), clearinghouse/EDI gateway, payment rails.
- Objects: `member` (plan, effective dates, coverage limits), `provider` (network status), `claim` (lines: procedure code, diagnosis, amount), `adjudication` (rule results, allowed amount, member responsibility), `payment`, `appeal`.
- Targets: 2M claims/day (≈25/s, bursts at batch upload); pay clean claims within days; every decision reproducible from stored inputs and rule versions.

## 2. Intake: XML/EDI and API
- Claims arrive as X12 837 EDI batches or API JSON. Validate structure, then **dedupe by claim control number + provider**: resubmitted claims due to retry are common; the same claim should not pay twice. Store the original payload immutably (object store, hash-addressed) — it is the legal record.
- Separate intake from adjudication with a queue. Intake returns accepted/rejected synchronously where the format allows; business decisions are async.

## 3. Eligibility and pricing
- Eligibility: member exists, plan active on service date (not today's date — claims arrive weeks later), procedure covered, deductible/out-of-pocket accumulators for the year. Accumulators are per member per benefit year and must be updated atomically — two claims for the same member processed concurrently share $500 of remaining deductible. Use a row lock or serialisable transaction on the member's accumulator.
- Pricing: allowed amount per procedure by provider contract (fee schedule or percentage of Medicare), in-network vs out-of-network. Versioned fee schedules with effective dates — the pricing version used is stored on the adjudication.

## 4. Adjudication as a versioned rules pipeline
- Rules run in order: policy checks → authorisation required? → medical necessity rules → pricing → cost-sharing (deductible, co-pay, co-insurance) → limits/accumulators updated. Each rule emits a result (pass/fail/reason code) recorded on the adjudication.
- A claim can split: some lines paid, some denied, some pended for review (needs more info from provider). Status machine: `received → pended | adjudicated(paid|denied) → paid → appealed`. Pended claims have a timer and auto-close with a deny reason if the provider doesn't respond.
- Reproducibility: store `rules_version`, `fee_schedule_version`, member snapshot and input payload hash. Re-running adjudication with the same inputs gives the same output; disputes are answered from the record, never re-derived from current config.

## 5. Payment and reconciliation
- Approved claims go to a payment batch (ACH/EFT) keyed by claim id; a payment file to the bank is generated per cycle. Idempotent: a claim has at most one payment unless adjusted. Denials and partial payments notify the member and provider with codes.
- Adjustments (a corrected claim replaces an old one) create a new adjudication version linked to the original, with a reversal + re-pay entry in the ledger — never mutate a paid claim.

## 6. What the interview is really checking
- Idempotent intake and immutable original record.
- Service-date eligibility and atomic accumulator updates across concurrent claims.
- Versioned rules/pricing so decisions are reproducible for audits and appeals.
- Pended workflow with timers; ledger-based adjustments instead of edits.

**Trade-offs to name:** synchronous adjudication (instant answer, ties request to rule engine load) vs queued (burst-safe, slow); upfront pends vs auto-deny (member experience); strict accumulator locks (correct, contention) vs optimistic (fast, retries); storing payloads in DB (easy) vs object store (cheap, needs join).

## 7. Follow-up that separates candidates
"Member has $1,000 deductible remaining; two clinics submit $800 claims the same minute." Answer: both claims pass eligibility with old accumulator unless the update is atomic; adjudication locks the member's accumulator row for the benefit year, processes one claim (deductible 200 left), then the second sees 200 remaining and applies 600 to coinsurance. Locking per member is fine because contention is per member, not global.

## 8. The 60-second summary
Intake EDI/API with dedupe and immutable payload → queue → service-date eligibility + atomic accumulators → versioned rules/pricing pipeline recorded per line → pended reviews with timers → idempotent payment ledger → adjustments as reversal+re-pay, all reproducible for audit.
