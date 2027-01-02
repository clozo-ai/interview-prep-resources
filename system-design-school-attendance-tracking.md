# Design a school attendance tracking system: the system design interview breakdown

**The prompt:** "Every morning teachers mark attendance for their class. Parents get a message if their child is absent. The district needs daily and monthly reports. Design it."

The interview is about **a daily, deadline-shaped workflow done by humans in a hurry, with notifications that must be accurate and reports that must be trustworthy**.

## 1. Clarify in one breath
- Actors: teacher (marks attendance for a class, corrects mistakes), parent (receives absence notice, submits a reason), school admin (reviews, follows up truancy), district (aggregates across schools), student (taps a card at the gate in some schools).
- Objects: `school` -> `class section` -> `enrolment` (student, section, term), `session` (section, date, period: homeroom, morning, afternoon), `attendance record` (session, student, status: present/absent/late/excused, marked_by, updated_at, reason), `absence notice` (record, channel, sent_at), `reason` (parent-submitted, admin-approved).
- Targets: a teacher can mark a class of 30 in under a minute; attendance for the morning session is complete before a configured time (say 9:30am); parents notified within minutes of an unexplained absence; reports reproducible for any past date.

## 2. The daily session and "complete" deadline
- Attendance is per `session` (a section on a date and period), not just per student per day - secondary schools mark each period. Each session has a state (`open`, `submitted`, `locked`); it is created automatically from the timetable each morning.
- The teacher sees the roster pre-filled with the previous status (or all present) and only marks exceptions - that is what makes a minute-per-class possible. Submit writes all records for the session in one transaction and moves the session to `submitted`.
- A watchdog looks for sessions not submitted by the deadline and nudges the teacher (and, if still open, the admin). Sessions can be reopened by the teacher or admin for correction, and every reopen is logged with who and when - a corrected attendance record must keep history.

## 3. Absence notices that are accurate and not spam
- The notice is generated from the record state: absent and unexcused -> notice. Critically, notices wait for the session to be submitted, not for each individual record, otherwise a teacher's mid-class correction produces a false alarm.
- Each notice is recorded per (attendance record, channel, version) so retrying a failed SMS never double-texts; if a parent adds an excuse in the app before the cut-off (say 30 minutes), the notice is suppressed or amended and the record status becomes `excused`.
- Channels and language preferences come from the guardian record (primary and secondary guardian, phone, email). Unreachable guardians are a data problem the admin dashboard should surface, not a silent drop.

## 4. Corrections and history
- An attendance record keeps its current status plus an append-only log of changes (`status`, `by`, `at`, `reason`). Reports read the current status; audits read the log. Editing a record after reports were issued does not rewrite past reports - a rerun of the report for a past date is versioned.
- Bulk operations: a whole-class "mark all present" then exceptions, a student on a field trip marked `excused` for a date range (a `planned absence` record that pre-fills the session), and a substitute teacher taking the class (the marking right comes from the timetable and an assignment, not from a fixed teacher id).

## 5. Reporting and truancy
- Two kinds of reports: a real-time-ish daily digest (by school, by section: present/absent/late counts, unmarked sessions) and a monthly attendance rate per student (present days / enrolled days), computed by a nightly batch over the day's records. Enrolled-days handling matters: a student who enrolled mid-month is not penalised for days before enrolment, and holidays or school closure days are excluded via the school calendar.
- Truancy rules are configuration per district: N consecutive unexcused absences or X% in a month triggers a letter or a case. The rule engine runs on the nightly rollup and creates actions for the admin, with the count visible and the evidence (dates) attached.
- Reports are snapshots when published (a PDF or export for a district is a stored version), so a later correction does not silently change a submitted report.

## 6. Scale, sync and edge cases
- The volume is modest (people, days, periods), but the shape is periodic: a burst at every school's morning. Sessions and rosters can be cached per school in the teacher app so marking works on bad classroom wifi; submitting queues offline and syncs with per-session versioning, rejecting a submit from a stale session.
- Gate-scan devices (card taps) are a second source of presence: they feed arrivals but do not override the teacher's session record; a mismatch (gate saw the student, teacher marked absent) flags for review rather than auto-correcting.
- Privacy: attendance is personal data of minors. Access is role-scoped by school and section; exports are logged; parents see only their own children.

## 7. What the interview is really checking
- Session-per-section-period model with state and completeness deadlines driven by a watchdog.
- Fast exception-based marking, one-transaction submit, reopen with audit history.
- Notices generated after submit, deduplicated per record-channel-version, suppressed by an early parent excuse.
- Append-only change log, snapshot reports that do not get rewritten, nights rollups with calendar and enrolment-day rules.
- Offline classroom marking with versioned sync, gate scans as a flag not an override.

**Trade-offs to name:** exception marking (fast) vs explicit mark per student (auditable but slow); notify after session submit (accurate, a bit later) vs per record (instant, false alarms); live reports (fresh) vs nightly rollups (stable, reproducible); gate scan as source of truth (automatic) vs teacher override (human judgment, can be gamed - flag mismatches).

## 8. Follow-up that separates candidates
"A teacher submits the 8:00am session marking a student absent, then 10 minutes later notices the student was present and edits it; the parent got an SMS at 8:05." Answer: notices are sent once per (record, channel, version) and the edit creates a new version; the system sends a short correction to the same channel ("our earlier absence message was a mistake"), the record's change log shows the submit and the correction with the teacher's name and time, and the daily report reflects the final state - with the parent-notified version recorded for audit.

## 9. The 60-second summary
Timetable-driven sessions per section and period are marked quickly by exception and submitted in one transaction before a deadline watched by a watchdog; notices are generated only after submit, deduplicated per record and channel, and suppressed by a 30-minute excuse window; every correction is an append-only log and reports are published snapshots on nightly rollups that respect holidays and enrolment dates; offline app sync is versioned per session and gate scans flag mismatches instead of overriding teachers.
