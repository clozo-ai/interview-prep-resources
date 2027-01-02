# Design a legal case management system: the system design interview breakdown

**The prompt:** "Design a case management system for a law firm. Matters have clients, documents, deadlines, time entries and bills. Lawyers need to see everything about a matter, roles control who sees what, and a missed deadline is a malpractice risk."

The interview is about **permissioned documents and deadlines on a case, with billing that must be defensible and a history that stands up in court**.

## 1. Clarify in one breath
- Actors: partner, associate, paralegal, billing clerk, client (limited portal access), conflicts/ethics check.
- Objects: `matter` (case, client, matter type, status, responsible lawyer), `contact` (person/org, party role), `document` (file, version, privilege flag), `deadline` (due date, rule, owner, reminder), `time entry` (who, when, minutes, rate, billable), `invoice`, `note`.
- Targets: matter timeline view fast; documents versioned and access-controlled; deadlines never silently missed; time entries traceable to invoice lines; audit of who saw/changed what.

## 2. Matter as the aggregate
- A `matter` is the unit of access control and context: tasks, documents, deadlines, notes, time entries and invoices hang off a matter. Access is granted at matter level by role and team (responsible attorney, assigned team, "need to know" flags for sensitive matters such as M&A).
- Ethical walls: a person or firm-side group can be excluded from a matter (conflict). Access check = "is user on the matter team AND not on the wall list". Walls are data with audit.
- Client portal: the client sees only documents and status their firm publishes to the portal - a separate visibility flag on documents, not the internal permission tree.

## 3. Documents with versions and privilege
- Files live in object storage; the DB holds document metadata, versions (each upload is a new immutable version with author, time, hash), and an access list. A document "edit" creates a new version; nothing is overwritten, so the file's history is complete.
- Privilege/confidentiality is a tag that affects sharing and must be preserved on export and in the portal; changing privilege is an audited event.
- Search: full-text index of document text and notes scoped to the user's matters (filter by matter ids at query time), so a search never leaks another matter's title.
- Legal hold: a matter can be on hold, which blocks deletion of its documents regardless of retention; deletions are soft and audited.

## 4. Deadlines and calendaring
- A deadline is a computed rule: trigger date (e.g., filing date) + a court/rule calendar (e.g., "21 days after service, extend to the next business day if it falls on a weekend/holiday") = due date. Store the rule, the inputs, the computed date and the jurisdiction calendar version, so a deadline can be explained and re-derived later.
- The deadline generates reminder tasks (T-30, T-14, T-7, T-1) assigned to owners; reminders go out via email/in-app; escalation to the supervising partner if not acknowledged. An acknowledged deadline is a state, not just a checkbox.
- Calendar sync to lawyers' calendars; a change in the trigger date recomputes and logs the old/new due date (never silently overwrite a deadline someone already acted on - show the delta and require confirmation).

## 5. Time entries, billing and trust
- Time entries are (matter, user, date, minutes, rate, narrative, billable flag, status draft/approved/billed). Rates come from a rate card (per user, per matter override); a billed entry is frozen into an invoice line so later edits do not change a sent bill.
- Invoice = a set of frozen lines from a period, with discounts, taxes and a total stored as a snapshot; sending is an event; client portal shows the invoice.
- Trust/retainer accounting: client funds received and drawn down by invoices - a ledger with entries, not a balance field, so it reconciles.
- Conflict check: search contacts/parties across matters when opening a new matter (adverse party names, affiliation) and store the result on the matter.

## 6. Audit, retention and multi-tenant
- Every read of a privileged document and every change is in an audit log (who, what, when, matter) - the log is append-only and exportable, because it may be needed in a dispute or for a client audit.
- Retention: closed matters kept per policy (often years); purge runs per policy but honors legal hold; export on client departure (their documents, an index, and the audit trail).
- Multi-tenant per firm with tenant id on every row and storage prefix; per-tenant document keys; no cross-tenant search.

## 7. What the interview is really checking
- Matter-level access with ethical walls, and separate client-portal visibility.
- Immutable document versions + privilege flags + legal hold + scoped search.
- Deadline as a rule + calendar version, recompute with confirmation, escalating reminders.
- Time entries frozen at invoicing, trust ledger, conflict check.
- Append-only audit that supports disputes.

**Trade-offs to name:** stored computed deadline (fast to list; must recompute on rule changes) vs compute on read (always current; harder to explain a past date) - usually store computed + rule snapshot; hard vs soft delete (soft + audit for legal; storage); full-text index per tenant (fast; isolation) vs global index filtered by matter (simpler ops; leak risk); a single document store per matter (isolation) vs one pool with metadata (cheaper; access checks critical).

## 8. Follow-up that separates candidates
"A court changes its rule on April 1 (deadline becomes 28 days instead of 21) and 200 open matters have a deadline computed under the old rule; some are already acknowledged." Answer: the rule set is versioned; the deadline stores the rule and calendar version it was computed with, so no silent change. On rule publication, recompute affected open deadlines and raise a review task showing old vs new due date for each matter; acknowledged deadlines are flagged for the responsible lawyer to confirm the new date; a log entry records who confirmed when.

## 9. The 60-second summary
Matters are the access unit, with role-based teams, ethical walls and a separate client-portal flag; documents are immutable versions in object storage with privilege tags, legal hold and matter-scoped search; deadlines are rules plus calendar versions that compute and explain a date, with escalating implementation reminders and recompute-with-confirmation; time entries freeze into invoice snapshots and trust is a ledger; an append-only audit log supports court and client scrutiny; everything is tenant-isolated.
