# Design a school tuition fee billing system: the system design interview breakdown

**The prompt:** "Private schools charge term fees with instalment plans, scholarships and sibling discounts. Parents pay online or at the bank. The office needs receipts and arrears reports. Design it."

The interview is about **billing that is a ledger per student with rules that change per term, receipts that must be official, and arrears that have to be actionable**.

## 1. Clarify in one breath
- Actors: parent/guardian (pays), school finance office (invoices, waivers, reconciles), admissions (fee structure at enrolment), bank or payment gateway (collects, reports settlements), student.
- Objects: `fee structure` (per grade, per term, components: tuition, transport, meals), `enrolment` (student, grade, term, fee structure version, scholarships, sibling link), `invoice` (student, term, line items, due date, amount, status), `instalment plan` (invoice, schedule), `payment` (invoice or on-account, amount, gateway ref, method, at), `receipt` (payment, number, PDF), `waiver/credit` (amount, reason, approved_by).
- Targets: an invoice for every enrolled student per term, mathematically correct and reproducible; a payment applied to the right invoice with an official receipt; an arrears report that the office acts on; late fees per policy; no double counting after a bank reversal.

## 2. Fee structure is versioned data per term
- A fee structure is (grade, term, components, amounts, effective date). Enrolments reference the structure version active for that term, so changing next year's fees does not recalculate this year's invoices.
- Discounts and scholarships are rules attached to the enrolment (percentage, fixed amount, sibling discount on second and later children, staff discount). The invoice generator expands: for each invoice line, the base amount from the structure, then each waiver as a separate negative line with its reason and approver. Never store only net totals - the lines are the evidence for a parent's question.
- Invoicing is a batch per term: for every active enrolment, generate one invoice (or instalment invoices) with a unique key `(student, term, invoice_seq)` so re-running the batch after a fix creates nothing twice. The batch produces a reconciliation report (count, total) the office checks before sending.

## 3. Instalments, payments and the ledger
- An instalment plan splits an invoice into scheduled amounts with due dates. Each scheduled amount is a receivable row; the parent pays them (full or partial) and the allocation satisfies receivables in due-date order by default, with override for specific invoices.
- Payments from the gateway arrive as webhooks and in settlement files; the system records the payment on the webhook (idempotent on gateway payment id) and confirms in reconciliation. A bank transfer is entered by the office or by a statement import with a reference field matched by student id or name.
- If a parent pays with no reference, the money sits in an `unallocated` pool until the office allocates it - this is normal in schools and must be modeled, not forced into a guess. Allocation writes the ledger links; nothing is deleted.
- Every payment generates a sequentially numbered receipt (PDF in object storage with a hash, number sequence per school per year, never reused). A reversal (bounced cheque, chargeback) is a new negative payment entry linked to the original, with a reversal receipt, not an edit.

## 4. Arrears and follow-up
- Arrears = receivables past due date minus allocations, per student and per invoice. A nightly job computes the arrears age buckets (1-30, 31-60, 61+) and late fees per policy (flat or percentage, with grace days, capped), each fee a new invoice line referencing the overdue receivable.
- The office dashboard lists students in arrears with amount, days, guardians' contact, last payment; reminders by email/SMS are templated and deduplicated per (invoice, step). Escalation to "no report card" is a flag the office sets, not an automatic action at first; the policy says who can set it.
- Statements per student: a statement of account (charges, waivers, payments, fees, balance) is a read model over the ledger, exportable as PDF for the parent or a meeting.

## 5. Reconciliation and the audit trail
- Daily reconciliation against the gateway settlement file and the bank statement import: matched payments marked cleared, unmatched flagged for the office, missing-on-gateway payments flagged. The ledger is append-only; corrections are compensating entries with a reason and an approver.
- Who changed what: every waiver, fee change, allocation override and reversal is an event with the user id and timestamp; a parent dispute ("I never got that waiver") is answered from the log.
- Retention: financial records kept per regulation (often 7+ years) with immutable receipt PDFs; student PII limited in exports and logs.

## 6. Peak moments and edge cases
- The busy period is the days before a due date and the first week of a term: gateway payments spike, the office enters bank transfers, reminders go out. Invoice generation runs once per term in a batch, not per request.
- Mid-term joiners are invoiced pro-rata per policy (per day or per month) - a rule with a date range, documented and visible on the invoice. Leavers get a final statement and credits/refunds.
- Scholarships that change mid-term are a credit for the remaining portion, not an edit of the original invoice. Siblings joining later trigger a recalculation of the sibling discount on next invoice, with a credit for the current term if policy says so.

## 7. What the interview is really checking
- Versioned fee structures and rule expansion into visible invoice lines; idempotent term batch with unique keys.
- Receivables and allocation, unallocated payment pool, append-only ledger, reversal as a new entry.
- Sequentially numbered hashed receipt PDFs; reconciliation against gateway and bank files.
- Arrears age buckets, policy-driven late fees, deduplicated reminders and statements of account.
- Audit trail for waivers/allocation overrides; pro-rata joiners, mid-term scholarship credits.

**Trade-offs to name:** invoice with line items (auditable) vs net amount only (simple, unexplainable); auto-allocate payments in due-date order (fast) vs manual allocation (accurate, slow); late fees automatic (consistent) vs office discretion (relationships, inconsistent); real-time gateway webhook (fast) vs settlement-file only (safer, delayed).

## 8. Follow-up that separates candidates
"A parent pays the full year in one transfer with the wrong reference; the office also enters the same transfer manually the next day when the statement arrives." Answer: the bank import creates a payment keyed by bank reference; the office entry is deduplicated by the same reference (or flagged as a possible duplicate with amount and date match), the payment is allocated to the oldest receivables, and any excess becomes a credit on the student's account with a visible balance - never negative invoices, never silently dropped.

## 9. The 60-second summary
Fee structures are versioned per term and expanded into invoice lines with waivers as visible entries; the term batch is idempotent per (student, term); receivables and an append-only payment ledger with an unallocated pool handle payments and reversals, and each payment gets a numbered hashed receipt; a nightly arrears job computes age buckets, late fees and reminders; gateway and bank settlement files are reconciled daily and every manual change is an audited event.
