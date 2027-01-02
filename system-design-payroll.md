# Design a payroll system: the system design interview breakdown

**The prompt:** "A payroll platform runs pay for 50,000 employees across 12 countries every month. Money must be correct to the cent, on time, and auditable for seven years. Design it."

The interview is about **correctness under money rules**, **a long-running batch that can resume**, and **an audit trail that never gets updated**.

## 1. Clarify in one breath
- Inputs: employee master data (salary, tax profile, bank account), time and attendance, one-off bonuses and deductions, tax tables per jurisdiction per year.
- One run per pay period per pay group. A missed or wrong run is a legal and trust problem, so the emphasis is on determinism and review, not on latency.
- Rates and tax rules change yearly and must be versioned, because a July correction may need last year's table.

## 2. Model pay as a pure calculation over immutable inputs
- Inputs are **snapshots**, not live pointers: when a run starts, freeze the effective employee records, the tax table version and the attendance rows into the run.
- `pay_run(id, pay_group, period, status, input_snapshot_id, rule_version, created_at, approved_by)`.
- `pay_item(run_id, employee_id, code, units, rate, amount, taxable, source_ref)` - every line traceable to the rule that produced it.
- The calculation is a pure function `(snapshot, rules) -> payslips`. Deterministic output means the same inputs always produce the same cent amounts, which is what makes re-runs, corrections and audits possible.

## 3. The run is a state machine, not a script
- `draft -> calculated -> reviewed -> approved -> paid -> closed`, with `recalculated` allowed from `calculated` only.
- Steps: snapshot inputs, compute earnings and deductions, validate, produce payslips and the bank file, submit payment, reconcile the bank's returns.
- Each step is idempotent: `calculate` overwrites the run's payslips keyed by `(run_id, employee_id, code)`; `submit payment` uses a batch id as an idempotency key so a retried API call never pays twice.

## 4. Validation before money moves
- Totals must balance: sum of net pay equals sum of net lines per employee; employer contributions reconcile separately.
- Anomaly checks compare against the previous period: net pay swinging more than 15%, zero pay for a normally paid employee, negative net, bank account changed in the last 24 hours goes to manual review.
- A **dry run** produces the full payslip set with no payment file. Most disputes are caught by a dry run a week before payday.

## 5. The bank file and reconciliation
- Payment files are generated per bank with a fixed format and a hash; the file that was sent is stored verbatim.
- After submission, banks return credits and returns (closed account, wrong IBAN). Returns and reversals are new **adjustment lines** in the next run, never edits to a paid run.
- Reconcile against the bank statement: matched, unmatched, partial. Unmatched items sit in a queue for a person, because only a person may decide what to do with a failed credit.

## 6. Immutability and audit
- A closed run is frozen. Corrections are new runs that reference the original (`adjusted_from_run_id`).
- An append-only `audit_event(actor, action, entity, before_hash, after_hash, at)` records approvals, edits and file generation. Nothing is hard-deleted; soft-delete with an actor and reason.
- Payslips are rendered to PDF once at close and stored with their content hash so what an employee downloaded in 2027 is reproducible in 2034.

## 7. Multi-country rules as data, not code
- Jurisdiction is a module implementing a fixed interface (gross to taxable, deductions, employer cost, filing exports). Each module is versioned and pinned per run.
- Adding a country is a new module plus a table set, not a branch in an existing one.

## 8. Trade-offs to name
- **Batch vs real-time:** payroll is a batch by nature - consistency for the period beats streaming updates.
- **Freeze vs live data:** freezing inputs at snapshot time removes mid-run drift at the cost of a late-arriving correction waiting for the next run; the correction is an adjustment line.
- **Automation vs review:** every anomaly goes to a human; the system's job is to make the review list small and complete, not to decide.

## What the interviewer listens for
- That the calculation is deterministic over frozen inputs.
- That money-moving steps carry idempotency keys.
- That adjustments are new lines, never edits to a paid run.
- That the audit trail is append-only with hashes.

**An employee's bank account was changed at 23:50 the night before payday. What does the system do, and where is that decision recorded?**
