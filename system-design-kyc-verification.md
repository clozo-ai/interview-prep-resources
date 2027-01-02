# Design a KYC verification service: the system design interview breakdown

**The prompt:** "A fintech must verify the identity of every customer before they can move money: document photo, selfie, sometimes a proof of address. Design the verification pipeline."

The interview is about **a pipeline of imperfect signals fused into a decision**, **latency against a human review queue**, and **being able to explain and defend each decision later**.

## 1. Clarify in one breath
- Input: document images (passport, licence, national ID), a selfie or short video, personal details (name, dob, address).
- Output: a decision (verified / rejected / needs review) with the checks that produced it, and a case file that is auditable.
- Constraints: fraud (forged docs, impersonation, synthetic identities), regulation (which documents are acceptable where), and fairness.

## 2. Pipeline stages
- **Capture quality:** client-side checks (glare, blur, crop, document in frame) give instant feedback before upload. Each document image gets a quality score; low quality can be recaptured, not silently rejected.
- **Document processing:** classify document type and country, extract fields (OCR + layout), validate formats (MRZ check digits, expiry date, issuing rules). Format validation catches many fakes cheaply.
- **Authenticity checks:** template matching, font/layout anomalies, tamper detection on the photo region, duplicate-document detection across accounts.
- **Face match:** compare selfie to the document photo; liveness check against photos-of-screens and masks. Return a similarity score, not a boolean.
- **Data checks:** name/dob consistency across document and form; sanctions and PEP screening; address verification if required.

## 3. Decisioning
- Each check emits a score or result into a case record; a policy engine (rules versioned by jurisdiction and product) combines them into a decision.
- Thresholds are calibrated on labelled data: high confidence auto-verifies, a middle band goes to manual review, clear failures reject. Never one global threshold for all countries.
- Scores and policy version are stored with the decision so a later audit can reproduce exactly why a customer was accepted.
- Manual review: a queue ordered by risk and age, with the crops and checks side by side; reviewer decisions feed calibration and become labels.

## 4. Correctness under retries and re-submission
- `case(id, customer_id, status, policy_version, created_at)`; `attempt(id, case_id, document_images, check_results, at)`.
- Every stage is idempotent per attempt; an upload retry doesn't create a new case. Re-submission after rejection is a new attempt on the same case with a reason.
- Vendor calls (OCR, face match, sanctions) have timeouts, retries and fallback vendors; a vendor outage leaves the case in `pending_checks`, not rejected.

## 5. Privacy and retention
- Documents are sensitive: encrypted per customer, access controlled, short-lived signed URLs, strict retention windows per jurisdiction, deletion on request with an audit record.
- Models on-device where possible (liveness) reduce data movement; only what's needed is stored.

## 6. Fraud and adversarial behaviour
- Attackers adapt: same document reused across identities, deepfake selfies, agent-run many accounts. Keep a velocity and graph store (shared device, shared document, shared address) to catch rings.
- Drift monitoring: watch the approval rate and score distributions per country and document type; a sudden shift means a new attack or a model regression.

## 7. Trade-offs to name
- **Auto-verify vs manual review:** every threshold trades fraud loss against review cost and customer drop-off; the drop-off at a slow review is real revenue lost.
- **Vendor vs in-house models:** vendors ship fast and handle many document types; in-house gives control and cost at volume - often a hybrid with a fallback.
- **Strict rejection vs step-up:** a soft failure (blurry selfie) should trigger a retry, not a rejection.

## What the interviewer listens for
- Stage-by-stage scores fused by a versioned policy, not a chain of hard-coded ifs.
- Case/attempt model, idempotency, and vendor fallbacks that don't auto-reject.
- Calibration from manual review labels and drift monitoring per segment.
- Privacy and retention as part of the design, not an afterthought.

**The approval rate for one country drops 20% overnight. Nothing in your code changed. What do you look at first, and how do you separate a vendor issue from a fraud wave?**
