# Design a clinical trial recruitment platform: the system design interview breakdown

**The prompt:** "Design the system that matches patients to recruiting clinical trials and manages their enrollment up to consent: eligibility screening, site capacity, and consent. Design it."

The interview is about **sensitive personal data, eligibility criteria that are a mix of structured facts and human judgment, and a workflow with a legal gate**.

## 1. Clarify in one breath
- Actors: patient (or a candidate found by a site), referring clinician, site coordinator, principal investigator (PI), sponsor.
- Objects: `trial` (protocol, conditions, eligibility criteria, sites), `site` (location, capacity, staff), `candidate` (patient, health facts, consent status, source: self-referral, clinic, registry), `screening` (candidate x trial: each criterion pass/fail/unknown), `enrollment` (candidate assigned to a site and slot), `consent` (form version, date, signed copy).
- Targets: only eligible patients reach screening (don't waste the PI's time), sensitive data stays within consent scope, the audit trail is complete for a regulatory inspection, and site capacity (slots for screening visits) is respected.

## 2. Eligibility is a rules expression, versioned with the protocol
- Criteria are structured where possible: age range, lab thresholds, prior treatments, diagnosis codes. Each criterion has a machine check where it can be computed from structured candidate data, and "requires clinician" otherwise. A criterion that cannot be computed is still stored, so the human decision is recorded against it.
- The protocol amendments change criteria. Store the criteria version on the trial; a screening evaluated against version 3 keeps version 3 - never re-evaluate a past screening against new rules and silently change the outcome.
- Screening result is a set of per-criterion verdicts (pass / fail / unknown-with-reason). The final verdict is "eligible / not eligible / pending tests". Explain that "not eligible on a soft criterion" often just requires confirming a lab value, so unknown is worth chasing.

## 3. Matching patients to trials
- Two directions: trial -> candidates (sponsor pulls candidates from a registry by criteria) and candidate -> trials (a patient searches by condition and location and sees trials they might join). Both are a filter over a candidate index plus distance and recruiting status.
- Pre-filter with indexed fields (condition code, age, sex, location radius) then evaluate the full structured criteria on the small set. Never evaluate every full protocol against every candidate at query time - that is the naive answer and it does not scale.
- Privacy-safe pre-screening: for registry-sourced candidates, matching may run with identifiers pseudonymised and only the site contact reveals identity. Say that this depends on consent, and that consent scope includes what the person agreed to be contacted about.

## 4. Site capacity and scheduling
- Each site has staff hours for screening visits and a headcount of enrolled patients the PI can take per month. This is a slot inventory again: capacity by (site, week, visit type), enforced with a hold when a candidate is proposed and a confirmation when the candidate accepts.
- Enrollment counts against capacity only once consent is signed - but a pending screening still needs a visit slot. Model both: a `reservation` (short-lived) and a `consumed slot` on enrollment.
- A candidate can screen for several trials at once; the system should not let two sites enrol the same person in conflicting trials. Cross-trial check is a service call at enrollment confirm, with a lock on the candidate id.

## 5. Consent is a document and a gate
- Enrollment requires a signed consent: form version, date, signer (patient or legally authorised representative), and a stored PDF (object storage). Consent is append-only; withdrawal is a new record, not a delete - and withdrawal triggers a downstream event that stops contact and marks the candidate's data retention policy.
- The consent record names the parties who can see the data. Access checks on the API include the viewer's sponsor/site, so one trial's sponsor cannot read another trial's candidates. This is just the beginning of the data isolation the interviewer wants to hear.
- Retention: trial data is kept for the regulatory period (years) after study close. Withdrawal stops future processing but does not delete the record immediately - it flags it for redaction at the end of retention. State that distinction explicitly.

## 6. The audit and the integration surface
- Every read of a candidate's health data by a site user is logged (who, what, when, why). This is the audit that inspectors ask for and it is why health data views are not simply a read-only SQL replica.
- Lab systems feed structured results; the trial platform subscribes to result events and updates the candidate record append-only. Consent to a trial is not consent to read labs from all providers - the source of each result is recorded.
- Operational reporting: per-site funnel (referred -> screened -> consented -> enrolled) and per-criterion failure rates, which sponsors use to rewrite criteria. That is a read model built from events, not an ad-hoc query on the write DB.

## 7. What the interview is really checking
- Structured eligibility rules with per-criterion verdicts and versioned protocols; unknown is a real outcome to chase.
- Pre-filter by indexed fields before evaluating full criteria; pseudonymised registry matching with a real consent scope.
- Site capacity as slot inventory, with a cross-trial conflict check under a lock at enrollment.
- Consent as append-only documents that gate visibility and retention, not a boolean.
- Access logging on all health-data reads and funnel metrics as an event-built read model.
