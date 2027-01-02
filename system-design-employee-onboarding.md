# Design an employee onboarding workflow system: the system design interview breakdown

**The prompt:** "When a new hire signs, HR, IT, facilities and the manager each have tasks to complete before day one: accounts, laptop, badge, contract, payroll, training. Build the system that tracks and runs it."

The interview is about **a long-running, multi-owner workflow where the state must survive days, deadlines must nudge the right person, and external systems are unreliable**.

## 1. Clarify in one breath
- Actors: new hire, manager, HR, IT, facilities, finance/payroll, the system (scheduler and notifier).
- Objects: `onboarding case` (hire, start date, status), `task template` (role/department/office specific), `task` (case, owner role or person, due date relative to start date, state), `document` (contract, ID proof), `integration job` (create account, order laptop, provision badge).
- Targets: nothing due before day one is missed; every task has an owner and a due time; the case is auditable; tasks handle dependency order (account before laptop).

## 2. Model it as a case with a template
- An onboarding case is created when the offer is signed (or manually), with a start date and attributes (role, department, office, seniority). A template expands into tasks: "laptop ordered" for all, "badge" only for office roles, "trading systems access" only for trading.
- Templates are versioned; a case copies the tasks it needs, so editing the template later does not rewrite cases in flight. Each task has `owner_role` (resolved to a person or a group queue), `due_offset_days` relative to the start date ("start - 3 days"), `depends_on`, and a checklist.
- Nothing is deleted: tasks can be skipped or marked not-applicable with a reason, and the case is complete only when all required tasks are done or waived.

## 3. Relative deadlines and the scheduler
- Store `due_at` computed at case creation from the start date (start - 3 days, start + 0 days). A start date change recomputes all open tasks' due dates and logs the change.
- A scheduler wakes periodically, picks tasks whose `due_at` is near or passed and state is open, and sends reminders to the owner (and escalates to the manager when overdue). Reminders are deduplicated per `(task, reminder_step)` so a restart never re-sends.
- Notification preferences are respected; a group queue reminder goes to whoever is on duty, not a single person who might be away.

## 4. External integrations as retried jobs
- Creating accounts, ordering hardware, provisioning a badge are calls into other systems that fail and are slow. Model each as an integration job with a state (`queued`, `sent`, `confirmed`, `failed`), an idempotency key per case-task, and a retry policy with backoff.
- A task can complete automatically when its integration job is confirmed (an identity system webhook or a polling check), or be completed manually with a reference number. Never mark the task done just because the request was sent - done means the output exists.
- A step that needs another step's output (laptop needs the account username) is a dependency edge: the scheduler does not start it until the dependency is confirmed. That is the whole reason to model dependencies instead of a flat list.
- Dead-letter: a job that keeps failing raises a task for IT support with the error and the last response, so nothing silently sits in retry-land.

## 5. Documents, signatures and compliance
- Documents (contract, tax forms, right-to-work) are uploaded to object storage with signed URLs, versioned and access-controlled by role. A signature step (e-sign provider or in-house) is a task with a signed webhook; the signed copy is immutable and stored with a hash.
- Compliance: some tasks must be complete before day one (contract signed, ID verified) and the case can show a red "at risk" badge when they are not. Audit log of who completed or waived what and when.
- PII is limited in logs and exports; onboarding data has a retention policy after the hire's start (or after they leave).

## 6. Visibility and the day-one experience
- Three views: the new hire's checklist ("what do I need to do"), the manager's view of their hires and at-risk items, and HR's board of all open cases by start date with red/amber/green.
- A pre-boarding portal lets the hire complete forms and see their first-day schedule; it is the same tasks, just filtered to owner = hire.
- Day one: a "welcome" summary of what is ready (laptop, badge, accounts) and what is pending; day one "case closed" requires a manager sign-off, which feeds the metrics (time to productive, task completion rate).

## 7. What the interview is really checking
- Case plus versioned template expansion, with relative due dates recomputed when the start date moves.
- Scheduler with deduplicated reminders and escalation, no missed tasks.
- Integrations as idempotent, retried, dependency-aware jobs where done means confirmed, with dead-lettering to a human.
- Documents in object storage with signature webhooks, hashes and role-based access.
- Dashboarding at-risk cases and a day-one readiness summary.

**Trade-offs to name:** copy template per case (edits don't hit in-flight, more rows) vs live template (consistent, dangerous mid-flight); fixed relative due dates (simple) vs auto-scheduling from workload (smarter, complex); synchronous integration calls (instant feedback, fragile) vs async jobs (resilient, slower); auto-complete from webhook (clean) vs manual confirmation (slower, more reliable for odd systems).

## 8. Follow-up that separates candidates
"An identity system is down for two hours on the Friday before a Monday start; the laptop has to be handed out Monday at 9am." Answer: the account job is `sent` and retrying with backoff, the laptop task stays blocked on its dependency edge (or has a pre-provisioned local account fallback), the case shows at-risk on HR's board, IT gets an alert when the job crosses its retry threshold, and once the identity system is back the job confirms and the scheduler starts the laptop task automatically without anyone re-triggering it.

## 9. The 60-second summary
Each hire is a case expanded from a versioned template into tasks with owner roles, relative due dates and dependencies; a scheduler sends deduplicated reminders and escalates overdue items, recomputing deadlines when the start date changes; external systems are invoked as idempotent retried jobs whose success confirms the task, with dead-lettering to a human; documents live in object storage with signatures and hash-anchored copies; dashboards show at-risk cases and the day-one readiness summary.
