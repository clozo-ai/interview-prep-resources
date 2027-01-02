# Design a flight delay compensation platform: the system design interview breakdown

**The prompt:** "Air passengers can claim compensation when their flight is badly delayed or cancelled. Design the service that collects claims, verifies them against flight and airline data, and pays out. Design it."

The interview is about **a claim whose eligibility is decided by external evidence, a workflow with legal deadlines, and a fraud surface that is mostly people claiming flights they were never on**.

## 1. Clarify in one breath
- Actors: passenger (claimant), airline, air-traffic data provider, payment provider, claims agent (for edge cases).
- Objects: `flight` (number, operator, route, scheduled and actual times, reason code), `booking` / passenger record (or evidence of travel), `claim` (passenger, flight, reason: delay/cancellation/denied boarding, state), `evidence` (boarding pass, booking confirmation, receipts), `decision` (eligible / rejected with rule), `payout`.
- Targets: decide most claims automatically and correctly; meet the legal clock (e.g. response within a defined period, payout within days of a decision); make fraud expensive enough to deter; keep a per-claim audit of why a decision was made.

## 2. Eligibility is a rule over facts, and rules differ by jurisdiction
- The rule set depends on the departure/arrival country, the carrier, and the distance band - so the flight's route determines which regime applies, and the same delay can be worth very different amounts. Model regimes as versioned rule sets and record the applied regime on the decision.
- Facts come from a flight-data provider and, where disputed, the airline. The important fields are actual arrival delay (not departure), whether the airline gave notice, the cancellation notice period, and the extraordinary-circumstances reason (weather, strike, ATC). The delay threshold and distance band pick the amount.
- Never compute eligibility from the passenger's input alone - the flight status is the evidence. The passenger's ticket tells you who was on the flight; the flight record tells you what happened. Cross-reference both.
- Extraordinary circumstances is the hard, partly human question: a structured reason code is a hint, not a verdict. The design should route "reason code says weather but provider has no weather event" to a human with a template.

## 3. Claim intake with evidence and dedupe
- Uploads (boarding pass photo, PDF booking) go direct to object storage via presigned URL, with OCR extraction into a parsed-evidence record; the original is kept and the parsed fields are editable but versioned. A claim is a state machine: `draft` -> `submitted` -> `verifying` -> `decided` -> `paid` / `rejected` -> `appealed`.
- Dedupe: one claim per (passenger, flight, reason) unless an appeal; a second claim for the same flight is linked and rejected as duplicate. But families file separately from one booking - so identify the passenger by name+booking reference, not the claim submitter.
- Idempotent submission keyed by a client token so a retried upload does not create two claims.

## 4. Verification is an async orchestration, not a waiting request
- On submission a workflow fans out: fetch flight actuals from the provider, check the booking reference against the airline (or the OTA), run the rule engine once facts are in, and produce a decision or a "needs evidence" request. Each step is a durable task with retries and a timeout; the claim stays visible with a live status instead of blocking a request thread.
- External providers are rate-limited and flaky: cache flight facts (they rarely change after the day of travel), back off, and mark a claim "pending data" when a provider is down rather than rejecting it. That is a common interview follow-up: fail open to human review, not to "rejected".
- Human review queue: claims requiring a discretionary call go to agents with the pre-filled facts and the rule citations; the agent's decision is recorded with reason code and becomes training data for rule refinement (not for anything you claim about ML results in the interview).

## 5. Money: decisions and payouts
- A decision is immutable once issued; an appeal creates a new decision version linked to the first. The payout references the winning decision, so paying twice requires two payouts against one decision - impossible if you enforce a unique constraint on `decision_id`.
- Payout rails vary by country (bank transfer, wallet, card); each payout attempt is idempotent by (decision, rail, attempt), and reconcile from the provider's settlement file. Failed payouts retry on a schedule; do not hold the decision state hostage to the rail.
- Taxes and fees: the tariff can tax compensation; this is a line item on the payout and a config-driven calculation. At scale, per-jurisdiction reporting is a read model over the payout ledger.

## 6. Fraud, abuse and the legal clock
- Common fraud: claiming a flight you did not take (not on the manifest), claiming a delay that did not happen (a different date or a codeshare flight number), duplicate claims across the family, and one user with dozens of claims. Controls: verify the booking reference against the airline, require matching passenger name, per-user velocity limits, device signals, and retain the evidence (photo) to defend a reversal.
- The legal clock starts from claim receipt, not from when verification finishes. So every claim carries a `respond_by` deadline computed from jurisdiction and receipt time; a dated job warns before breach and escalates to review. This is an SLA on the claim, not just a queue timeout.
- Notifications at each stage (received, need evidence, decided, paid) via email with a status page; the claimant does not need an account.

## 7. What the interview is really checking
- Eligibility decided by facts from an external flight source under a jurisdiction-and-distance rule set, stored with the decision.
- Intake with presigned uploads, OCR extraction kept versioned, and dedupe by passenger+flight.
- A durable async verification workflow that degrades to "pending data" and human review rather than rejecting on provider failure.
- Money idempotency: unique payout per decision, retrying rails, and a payout ledger for reconciliation.
- Fraud controls tied to real evidence, plus a per-claim legal deadline driven by receipt time.
