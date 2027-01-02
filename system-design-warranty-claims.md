# Design a warranty claims system: the system design interview breakdown

**The prompt:** "Design warranty claims for a manufacturer: a customer registers a product, files a claim with photos and a receipt, the claim is validated against warranty terms, and a repair, replacement or refund is issued."

The interview is about **entitlement rules that vary by product and region**, **a claim state machine with evidence**, and **fraud checks that are explainable**.

## 1. Clarify in one breath
- Actors: customer, support agent, repair partner, fraud reviewer.
- Objects: `product_registration`, `warranty_policy`, `claim`, `claim_evidence`, `resolution`.
- Targets: customer gets a decision in hours, no claim paid twice, every decision cites the policy clause that allowed it.

## 2. Warranty policy is data
- A policy is a set of rules per product line and region: coverage length from purchase or registration, what is covered, exclusions, proof required, and the resolution ladder (repair, replace, refund).
- Rules are evaluated by a small engine against facts: purchase date (from receipt OCR or registration), serial number, registration date, claim history, region. The evaluation result is stored on the claim as a list of clauses with pass/fail.
- Policies are versioned and effective-dated; a claim is evaluated against the policy in force on the purchase date unless local law says otherwise — state which and store the chosen policy version on the claim.

## 3. Claim intake and evidence
- Intake creates a claim in `submitted` with an idempotency key from the form session, so a double-tap does not open two claims.
- Evidence (photos, receipt, serial photo) uploads direct to object storage with presigned URLs; the claim references the keys and is not `under_review` until the minimum evidence set for that policy is present.
- Receipt OCR extracts merchant, date and amount into fields the customer confirms; the confirmed values are stored with the extraction confidence, and the original image stays attached for audit.

## 4. State machine and adjudication
- `submitted -> evidence_pending -> under_review -> (approved | denied | info_requested) -> in_resolution -> resolved | closed`.
- Adjudication runs automatically when evidence is complete: entitlement rules pass, then a fraud score below the threshold means auto-approve for low-value claims and route the rest to an agent queue.
- `info_requested` pauses the claim with a deadline for the customer; past the deadline the claim auto-closes with a reason, and a new reply re-opens it within the window.
- Every transition is conditional on the current state and stores the actor, so two agents acting on the same claim cannot both resolve it.

## 5. Resolutions and money
- A resolution is one of: repair (creates a work order with a partner), replace (creates a shipment order referencing a SKU), refund (creates a ledger credit to the original payment method, or store credit).
- Only one active resolution per claim: a unique constraint on `claim_id` where `state = active`. Issuing a replacement after a refund requires voiding the first resolution, recorded as an event.
- Refund lines are written to a ledger keyed by `claim_id` and resolution id, so a retried refund API call posts once.

## 6. Fraud checks that can be defended
- Signals: serial already claimed before, receipt date after claim date, more than N claims per customer per quarter, photos reused across claims (image hash), shipping address mismatch.
- Each signal contributes a weighted score and a human-readable reason; the score and reasons are stored on the claim so a denial letter and an appeal review can both quote them.
- Never auto-deny on score alone without a reviewer for claims above a value threshold; that threshold is a policy field, not code.

## 7. Trade-offs to name
- **Rule engine vs hard-coded checks:** rules let business change coverage without a deploy; hard-coded checks are faster to build and turn every regional exception into a branch.
- **Auto-adjudicate low value vs review everything:** auto is fast and accepted by customers for small claims; reviewing all builds trust at the cost of turnaround time.
- **Versioned policies by purchase date vs claim date:** purchase-date policy is what the customer bought; claim-date policy is easier to administer. Pick per jurisdiction and record it.

**The one line to land:** a claim is a state machine evaluated against a versioned warranty policy, with evidence and clause-level decisions stored on it, and exactly one active resolution that writes money to a ledger once.
