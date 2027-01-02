# Design a patient portal: the system design interview breakdown

**The prompt:** "Design a patient portal where patients book appointments, view lab results, message their care team, and download records. Hospitals are the tenants and records are regulated. Go."

The interview is about **tenant isolation under regulation**, **who is allowed to read a medical record**, and **an audit trail you cannot quietly edit**.

## 1. Clarify in one breath
- A portal serves many hospitals (tenants); a patient can be a patient at more than one.
- The clinical system (EHR) is the source of truth; the portal is a read-mostly projection plus a few writes (booking, messages, forms).
- Regulated: every access to a record is logged, export must be complete, and a mistaken identity merge must be reversible.

## 2. Identity is the hard part
- A patient identity is **not** an email. `patient(id, tenant_id, mrn, dob, name, contact)` where MRN is the hospital's medical record number.
- Sign-up links a login to a patient record by matching on (name, dob, last-4 of phone or SSN) plus an invite code printed on a statement; a weak match goes to a "pending verification" state.
- Duplicate records occur constantly (same person registered twice). A merge is a stored merge record `(survivor_id, merged_id, merged_by, merged_at)` that can be undone; the portal always resolves through the merge table rather than rewriting rows.
- Auth: email/OTP plus optional passkeys. Step-up verification for anything sensitive (messaging, downloads). Session bound to one patient context; a proxy/parent access is a separate grant with its own scope and expiry.

## 3. Authorisation and the audit log
- Patients can read only their own records; care team members read the patients assigned to them within their organisation. Model this as `access_grant(subject, patient_id, scope, granted_by, expires_at)`.
- The portal's own policy check in front of every read returns a decision plus a reason; any access is written to an **append-only** audit log `(actor, patient_id, resource, action, at, request_id)` with a hash chain per tenant so tampering is detectable.
- Break-glass access (clinician not on the care team) requires a typed reason, is logged loudly and is reviewable.

## 4. Lab results and records
- Lab results arrive from the lab interface (HL7/FHIR feed) into an ingestion queue; each message is validated, mapped to a patient via MRN, and stored as an immutable `result(id, patient_id, panel, values_json, collected_at, released_at)`.
- Results are often **held** until the clinician releases them; the portal filters by `released_at <= now`, not by whether the row exists. Release is a state change, not a new row.
- Documents (PDFs, images) live in object storage, encrypted at rest with per-tenant keys; the portal serves short-lived signed URLs and logs the download.
- Export: a background job assembles a full record package (FHIR JSON + documents) with a manifest and checksum; the patient gets a one-time link that expires.

## 5. Messaging with the care team
- Threads scoped to a patient and a department; messages are append-only with `client_msg_id` for idempotency.
- Routing: a message goes to a triage queue, not a named inbox, so nothing is missed when a nurse is off shift. SLA timers per priority; urgent keywords route to a human faster and never auto-answer.
- Unread is a per-user pointer, not per-message flags. Attachments go through the same encrypted storage path.

## 6. Appointments
- Booking calls the scheduling service which holds the real slot lock; the portal shows cached availability with a short TTL and treats a booking failure (slot taken) as a normal outcome.
- Waitlist: patients can join for a cancelled slot; cancellation triggers an offer to the top of the list with a short claim window.

## 7. Trade-offs to name
- **Real-time sync vs nightly batch from EHR:** near-real-time for results and appointments, batch for bulk history backfill.
- **Portal-owned identity vs SSO with the hospital:** SSO for staff, portal identity for patients, linked by MRN.
- **One global patient vs tenant-scoped records:** patient-scoped login, tenant-scoped records, explicit cross-tenant consent when sharing.

## What the interviewer listens for
- Patient identity by MRN with a merge table that can be undone.
- Access grants checked per read, with an append-only, tamper-evident audit log.
- Results filtered by release time, immutable rows, encrypted storage with short-lived URLs.
- Messaging routed to a triage queue with SLAs, not to a named person.

**A mother wants proxy access to her 16-year-old's portal. At 18 the law says the teen controls it. What data model and rule change at midnight on the birthday, and what do you log?**
