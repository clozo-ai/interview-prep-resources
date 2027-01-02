# Design a lab results portal: the system design interview breakdown

**The prompt:** "A hospital lab runs blood tests and publishes results to a patient portal. Some results are critical, some are added later, and some must be held back until the doctor has seen them."

The interview is about **results as versioned observations**, **release rules that are part of the data**, and **privacy on a shared phone at 2am**.

## 1. Clarify in one breath
- Actors: patient, lab technician, ordering physician, lab system (LIS).
- Objects: `order`, `specimen`, `result` (analyte, value, unit, reference range, flag), `report`, `release_rule`, `view_event`.
- Targets: results appear within minutes of verification, a result is never visible before it is released, the patient can see what changed between report versions.

## 2. Model results as observations, not one blob
- One row per **analyte observation**: `order_id, analyte_code, value, unit, ref_low, ref_high, abnormal_flag, status, verified_by, verified_at`. A panel is a set of observations, so a corrected value replaces the old one as a new version with `supersedes_id`.
- A `report` is a named, versioned grouping of observations rendered for display; the portal shows the latest report version and a diff against the previous one. Nothing is overwritten — a corrected potassium is visible as corrected, which is exactly what a patient and a doctor both need.
- Reference ranges are effective-dated and sex/age-dependent rows; store the range **applied at verification** alongside the value, because ranges change and the historical flag must not.

## 3. Release rules are data
- Each order has a release policy: `auto_on_verify`, `after_physician_review`, or `delay_until (time)` (e.g. 48h for sensitive results), plus `critical` which triggers an immediate notification to the ordering physician and a call task before the patient sees it.
- The portal API enforces release on the server: a result without a `released_at` is simply not in the response. Hiding in the UI is not a rule.
- Critical values follow a notification state machine (`detected -> physician_notified -> acknowledged -> patient_released`) with escalation after N minutes; the audit trail stores who was paged and when.

## 4. Specimens and orders as a workflow
- An order moves `placed -> collected -> in_lab -> resulted -> verified -> released`, every transition stamped with actor and station. Specimen barcode is the key; a mislabelled specimen is a re-collection event linked to the same order, not a new order.
- Partial results are normal: some analytes are ready in an hour, cultures take three days. The portal shows a panel as "pending 2 of 8" rather than an empty page.

## 5. Access and privacy
- Patients authenticate with OTP or a magic link; sessions are short, and the results endpoint checks patient identity and an active consent link (`order -> patient_id`) — including proxy access for children or dependants, which is a scoped grant with an expiry.
- Every view is logged (`who, what, when, ip`) and the patient can see the access log. Sharing is an explicit, expiring, read-only link with a token, revocable.
- Push the "your results are ready" notification without values in the payload; the deep link asks for auth first.

## 6. Interop and failure
- The LIS sends HL7/FHIR messages through an ingestion queue. Ingest is idempotent on message id; an out-of-order correction arriving before the original is parked until its predecessor lands or applied as a newer version if the sequence says so.
- If the ingestion queue backs up, the portal degrades to "results pending" per order instead of failing the whole page.

**Trade-offs to name:** one observation per row (queryable, versioned, more joins) vs PDF-only reports (easy, unqueryable); server-enforced release (safe, more state) vs UI hiding (leaks via API); immediate release (patient-friendly) vs physician-gated (clinically safer).

## 7. Follow-up that separates candidates
"The lab corrects a haemoglobin from 9.1 to 11.2 three hours after the patient saw it." Answer: new observation version with `supersedes_id`, report version 2, the portal marks it corrected, a notification is sent, and the view log shows the patient saw v1 — no silent edit.

Full breakdown in the repo: `system-design-lab-results-portal.md`.
