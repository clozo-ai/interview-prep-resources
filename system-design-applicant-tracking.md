# Design an applicant tracking system (ATS): the system design interview breakdown

**The prompt:** "Design an applicant tracking system for a mid-size company with 300 open roles. Candidates apply, recruiters move them through stages, interviewers submit scorecards, and the company must keep every application's history and be able to answer why a candidate was rejected."

The interview is about **a workflow with many moving stages, permissions on who can see what, and an auditable history that survives edits**.

## 1. Clarify in one breath
- Actors: candidate (apply, withdraw), recruiter (pipeline, notes), hiring manager (review, decide), interviewer (scorecard), admin (stages, templates, retention policy), integrations (job boards, calendar, email).
- Objects: `job`, `application` (candidate x job), `stage` (applied, screen, interview, offer, hired, rejected), `scorecard`, `note`, `attachment` (resume), `event` (stage change, email), `user`/`role`.
- Targets: apply takes <2s; pipeline view fast with 10k applications per job; every stage change attributed and timestamped; candidate data deleted on policy; no candidate sees another's data.

## 2. Application as an event-sourced pipeline
- The heart is `application`, whose current `stage` is a projection over an append-only `application_event` log (stage changed by whom, when, with reason code). The log gives audit ("why rejected" = reason code plus the notes/scorecards visible at that time), reporting (funnel times between stages), and safe retries.
- Keep a `current_state` table for fast list views, derived from the log; rebuild it if needed. This is the standard event-sourcing split: log is truth, state is a cache.
- Stage transitions are a small state machine per job, defined as data (stage list, who can move, required fields like a rejection reason), so admins configure pipelines without code.

## 3. Data model and access control
- Candidate profile is shared across applications (a person may apply to several jobs); the `application` is the unit of access. Recruiters see applications to their jobs; interviewers see only the applications they are scheduled on, and only the fields the job's policy exposes (e.g., hide salary expectations from interviewers).
- Notes and scorecards have visibility (private to author, hiring team, all). Enforce at query time with a role + team check, and keep attachments behind signed URLs so a leak of a URL expires.
- Multi-tenant: if the ATS serves many companies, every row carries `company_id` and every query filters on it; a shared schema with a tenant column is simplest, with row-level security in the database.

## 4. Resume upload and parsing
- Upload goes to object storage via a pre-signed URL; the application row references the file key. Parsing runs async: extract text, guess name/email/skills, store the parsed result with a confidence and let the recruiter correct it. Never block the apply submit on parsing.
- Dedupe: match on normalized email plus phone to link a new application to an existing candidate; flag duplicates rather than merging silently.
- Search: index parsed fields and notes in a search engine for "find candidates with Kafka experience"; keep the structured database as the truth.

## 5. Scorecards, scheduling and email
- Scorecards are submitted by the interviewer after the interview; the application's stage machine requires N scorecards before moving to a decision stage. Reminder jobs nudge missing scorecards.
- Scheduling touches a calendar API (interviewer availability, room/video link); treat the interview as a booking with an id that both the calendar event and the application reference.
- All candidate email goes through templates and is logged as events on the application, so "what did we tell this candidate" is answerable from the log. Sending is async via a queue with retries; bounce/spam complaints are recorded.

## 6. Retention and the right to be forgotten
- Per-company retention policy (e.g., delete rejected candidate data after 12 months). A scheduled job finds expired applications and runs a deletion workflow: remove attachments, anonymize the profile, keep a minimal aggregate row for reporting if the policy allows. Deletions are logged (tombstone) so audits can show it happened.
- GDPR-style export: assemble the candidate's profile, applications, events and notes into a downloadable archive - the log makes this a straightforward projection.

## 7. What the interview is really checking
- Pipeline as a configurable state machine over an append-only event log, with a read projection.
- Access control at application granularity, plus field-level visibility for interviewers.
- Async parsing/search indexing, never on the submit path.
- Everything a candidate was sent or told is an event; retention/deletion is a workflow, not a delete statement.
- Tenant isolation in a shared database.

**Trade-offs to name:** event log + projection (audit and rebuilds; more moving parts) vs mutable rows (simple; history lost); shared candidate profile (no duplicate entry) vs per-application copy (simpler isolation); search engine index (fast fuzzy search; eventual consistency) vs SQL only (consistent; slow text search); anonymize-in-place (simple) vs separate archive table (cleaner reporting).

## 8. Follow-up that separates candidates
"A candidate applies to two jobs and asks to be deleted; a recruiter has a note on one application and the other is in an offer stage with an accepted offer." Answer: deletion is per candidate with a policy exception for applications under a legal/offer hold; the workflow deletes attachments and anonymizes the profile everywhere, keeps the offer record's minimal fields with a pseudonymized id, logs the tombstone, and tells the two jobs' recruiters.

## 9. The 60-second summary
Application state is a projection over an append-only event log; stage machine configured per job with required fields and reasons; application-level access with field visibility and signed URLs for attachments; async resume parse and search index off the submit path; scorecards and emails as events; retention and export built as projections over the same log; tenant id on every row.
