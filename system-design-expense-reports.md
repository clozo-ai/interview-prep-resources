# Design an expense reporting system: the system design interview breakdown

**The prompt:** "An expense system handles 5 million expense reports a year for 200,000 employees. Reports have line items with receipts, go through an approval chain, and get paid out through payroll or an ERP. Policy violations must be caught. Design it."

The interview is about **workflow correctness**, **an approval chain that is data not code**, and **the boundary between the record and the money**.

## 1. Clarify in one breath
- An **expense report** has a header (employee, cost centre, currency), **line items** (date, amount, category, receipt, merchant), and a **state**: draft, submitted, in review, approved, rejected, paid, exported.
- The **approval chain** depends on the amount, the category and the cost centre - it is policy, evaluated at submission.
- A **policy check** flags violations (over limit, no receipt, weekend airfare needing reason) - flags are advisory unless the policy says blocking.
- Money leaves through a separate **export** to payroll or ERP; the system is the record of truth, not the payer.

## 2. State machine first, everything else after
- Every transition is explicit and audited: `(report_id, from_state, to_state, actor, at, reason)`. The legal transitions are a table, and no code path can set a state without going through it.
- Submission is one transaction: validate lines, run policy checks, compute the chain, write the `submitted` event. A report that fails validation never leaves draft.
- Approval is `UPDATE report_step SET done_at=now(), actor=? WHERE report_id=? AND step_no=? AND done_at IS NULL` - one conditional update, so two approvers acting at once cannot both advance.

## 3. The approval chain is resolved at submission
- Policy is a small rule table: `(min_amount, max_amount, category, cost_centre) -> approver role(s)` plus the employee's manager and their manager for large amounts.
- At submission the chain is **snapshotted into rows**: `(report_id, step_no, approver_id, status)`. Later org changes do not reroute an in-flight report; the snapshot is what reviewers and auditors see.
- Parallel steps (cost centre owner and project lead) share a `step_no`; the step is complete when every approver in it has acted, and one rejection ends the chain.
- Delegation is a row `(manager_id, delegate_id, from, to)` resolved when the snapshot is taken.

## 4. Receipts: upload first, attach by id
- The client uploads files to object storage via a pre-signed URL and receives an `attachment_id`; the line item references attachment ids.
- The upload is completed before submit; a line with a missing receipt is a policy flag, not a broken transaction.
- OCR runs asynchronously on the attachment and produces a suggested merchant/amount/date; the suggestion is pre-filled and the user confirms, so the stored line is always user-confirmed data.

## 5. Money and currencies
- Each line stores its own currency and the amount; the report stores the **card currency total** and a conversion rate snapshot per line taken at the transaction date.
- Rate lookup is a cached daily table (per pair per date); a missing rate falls back to the nearest previous date with a flag, never to "1".
- Reimbursement totals are computed once at approval and stored on the header, so a later rate change cannot change what is paid.

## 6. Export and payment are downstream
- On `approved`, the report is queued into an export batch per payroll cycle. The batch marks each report `exported` with a batch id - idempotent: a report already in a batch is skipped, so a retried job cannot double-pay.
- The ERP returns a payment reference, stored on the report; a failure comes back as a row, not a lost report, and is retried in the next cycle.

## 7. Reporting, audit, and edges
- Reporting reads a replica or a warehouse stream; the one live view is "my reports" and "my approvals" for a manager - both are narrow index reads on `(employee_id, state)` and `(approver_id, state)`.
- **Mileage and per-diem** are categories with their own calculators (distance rate tables, per-diem by city); the result is stored as a plain line item with the rate version attached.
- **Amendments** to an approved report create a new revision with a `supersedes` pointer; the paid record stays intact, and the delta is a second report.

## 8. What the interviewer is listening for
- "The state machine is a table with an audit row per transition; approval is a conditional update."
- "The approval chain is snapshotted at submission, so org changes do not reroute in-flight reports."
- "FX is snapshotted at the transaction date; the paid total is fixed at approval."
- "Export batches are idempotent, so a retry cannot double-pay."
