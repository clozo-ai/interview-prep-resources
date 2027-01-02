# Design a student information system (school records): the system design interview breakdown

**The prompt:** "A school district runs 400 schools, 2 million students, 60 million grades a year. Teachers enter grades and attendance, report cards are generated four times a year, and parents read their own child's record. Design it."

The interview is about **hierarchical tenancy**, **auditability of grades**, and **batch jobs that must be correct rather than fast**.

## 1. Clarify in one breath
- Hierarchy: district -> school -> class (section) -> enrollment -> student. A teacher teaches sections; a student is enrolled in a section for a term.
- **Attendance** is a daily fact per student per section. **Grades** are per assignment per enrollment, and a **report card** is a snapshot of computed grades at a point in time.
- Parents see only their children; teachers see only their sections; the district sees aggregates.
- A grade change after a report card was issued must be visible, traceable, and must not silently rewrite history.

## 2. Tenancy and permissions follow the hierarchy
- Every row carries `school_id` (and `section_id` where relevant). Sharding by `school_id` keeps one school's data on one shard: a report card run for a school is a single-shard scan.
- Authorization is a role on a scope: `(user_id, role, scope_type, scope_id)` rows - teacher of section 42, parent of student 917. A query is filtered by the set of scope ids the user holds; cache the scope list per session.
- Row-level filtering at the data-access layer, not in each query, so a forgotten filter cannot leak another child's grades.

## 3. Grades are an append-only ledger with a current view
- `grade_entry` rows: `(entry_id, enrollment_id, assignment_id, score, max_score, entered_by, entered_at, supersedes_entry_id, reason)`.
- A correction inserts a new entry pointing at the one it supersedes; the current grade for an assignment is the latest entry in that chain. Nothing is ever updated in place, so "who changed this and when" is a query, not a log hunt.
- A change after report-card issue is allowed only with a `reason` and is marked `post_close=true`, which is what an audit or a transcript revision looks at.
- The weighted course grade is a derived number cached on the enrollment and recomputed whenever an entry lands, in the same transaction - it is one row, not an aggregate over thousands.

## 4. Report cards are snapshots, not live views
- When a term closes, a job writes one `report_card` row per enrollment and one `report_card_line` per course with the computed grade, letter, credits and comments. The PDF is rendered from the snapshot, not from live data.
- That is the single decision that makes transcripts defensible: a parent printing a report card a year later sees exactly what was issued.
- The job is idempotent per `(term_id, school_id)`: rerunning overwrites the snapshot only while the term is still open; once `issued_at` is set, a rerun creates a revision.

## 5. Attendance is a small write, a big read
- One row per `(student_id, section_id, date)` with a status code, written as a bulk upsert per class per day - the teacher's roster submission is one request, one transaction.
- A unique key on `(student_id, section_id, date)` makes the upsert idempotent, so a double-tapped submit does not create two records.
- Attendance rate queries are precomputed nightly into a per-student summary; the raw table is only ever read for a date range on one student.

## 6. Imports, integrations, and the yearly reset
- Enrollment comes in from the district SIS as a CSV or API: a staging table, a validation pass with per-row errors, then an upsert keyed on `(student_id, section_id, term_id)`. Never reject the whole file for one bad row.
- The school year rollover clones templates (sections, assignments) into the new term as new rows; the old term is frozen, and the freeze is a flag on the term that write paths check.
- IEPs, medical notes and discipline records are separate tables with tighter scope rules - the parent of a child sees their own, the teacher sees a summary, nobody sees across schools.

## 7. Reporting reads replicas
- District dashboards (enrollment, attendance, proficiency) read from a replica or a warehouse fed by change capture, never from the primary during a school morning.
- The one thing that must be live is the teacher's gradebook page for a section: a single-shard, single-section read that is cached per section and invalidated on write.

## 8. What the interviewer is listening for
- "Grades are an append-only chain, corrections supersede rather than overwrite."
- "Report cards are snapshots; PDFs render from snapshots, so history is defensible."
- "Tenancy is a school_id shard key plus scope-based roles enforced at the data layer."
- "Term close freezes writes; rollover clones into new rows; reporting reads replicas."
