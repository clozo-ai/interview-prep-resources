# Design a student loan servicing system: the system design interview breakdown

**The prompt:** "Design the system that services student loans: disburses funds to schools, tracks balances, bills students monthly, handles repayment plans and delinquency. Design it."

The interview is about **money that accrues daily, rules that are retroactive, and a ledger you must be able to rebuild from the start**.

## 1. Clarify in one breath
- Actors: student borrower, school, loan servicer staff, lender (owner of the money), credit bureau.
- Objects: `loan` (borrower, school, programme, principal, rate, disbursement schedule), `disbursement` (amount, term, date), `interest accrual` (daily by rule), `payment` (amount, date, applied-to split), `repayment plan` (standard, income-driven, deferment, forbearance).
- Targets: the balance is always the sum of the ledger; a payment applies in the right order (fees, interest, principal); a change of plan re-computes without losing history; late fees and collections are consistent.

## 2. The ledger is the truth, the balance is a projection
- Every money movement is an append-only ledger entry with a type (`disbursement`, `interest_accrual`, `payment`, `fee`, `adjustment`, `writeoff`), an amount, an effective date and a correlation id (payment id, plan id). The current balance is a cached projection rebuilt from the ledger; if the two disagree, the ledger wins and you can say why.
- Interest accrual is a daily job per loan: `balance * rate / 360` (or the lender's basis). Run it per effective date, idempotent by `(loan_id, date)`, so a re-run of last Tuesday's job does not double the interest. A plan change mid-period splits the day or recomputes forward - never retroactively edit past accrued entries without an `adjustment` entry that shows the change.
- Money math is integer minor units plus an explicit currency; ratios are handled carefully. Say that you store amounts in cents to avoid float drift and that rounding of daily accrual is a policy with a residual tracked per loan.

## 3. Disbursement and enrolment
- A loan is not fully disbursed at once: it is a schedule of tranches tied to enrolment periods. Each tranche checks: the school's enrolment confirmation, the amount within the programme limit, and no duplicate for the same term. The check pattern is like billing against a subscription period.
- Disbursement is a money-out event with a receipt; if the bank rail fails you have an `in_flight` state and reconcile from the bank file, not from a timeout. Idempotent by (loan, term, tranche number).

## 4. Billing and repayment plans
- A monthly statement is a generated document from the ledger as of a statement date, not a stored balance you update. Store the statement and its entries so the borrower sees exactly what the servicer saw.
- Repayment plans are versioned rules (standard 10-year amortization, income-driven % of discretionary income, deferment/forbearance with capitalised interest). A plan change creates a new plan version effective on a date; the schedule from the effective date is recomputed forward, and the accrual continues daily regardless. Capitalisation (adding unpaid interest to principal) is a ledger `adjustment` entry with a reason, so the history is never ambiguous.
- Payment application order is policy data: fees -> interest -> principal (often mandated). Each allocation is a ledger split. An overpayment goes to the next payment or refunds according to the policy; do not silently create negative principal.
- Auto-pay: a dated schedule reads the payment method, creates a payment attempt, and retries by a defined schedule (say 3 attempts on different days) before marking it failed. Idempotency is the payment attempt id passed to the provider.

## 5. Delinquency, deferment and the clock
- Delinquency is a derived state, computed from the scheduled due amount versus what was paid by the due date. Days past due are a projection over the schedule - not a column you increment daily and hope it is right. Late fees are ledger entries created by a dated job when a threshold is crossed, with at most one per threshold.
- Deferment and forbearance pause the schedule but not the clock on the plan's remaining term unless the rules say so; interest may still accrue. Model these as plan events with start and end dates and let the schedule recompute. This is where most interviews find the candidate has assumed interest simply stops.
- Collections: after N days, hand off the account and send an event with the ledger snapshot; the collector sees the same ledger, and payments still land in your ledger with a source tag.

## 6. Retroactive rules and scale
- Law or lender changes (a new forgiveness rule, a rate change on existing loans) are retroactive for many loans. Because the ledger is append-only, you replay: post `adjustment` entries per loan for the affected period, each tied to a rule version and a batch id. Say that you can then reverse the batch (new entries with equal and opposite amounts) if the rule was wrong - which you cannot do if you edited balances.
- Scale: millions of loans x 365 daily accrual entries is billions of rows a year. Partition the ledger by month (or loan bucket), aggregate closed periods, and keep hot balances in a projection. A statement generation job is batch per billing cycle, driven by a partition cursor, resumable.
- Reporting for the lender and regulator: balances, disbursements, delinquency cohorts are all rebuildable from the ledger; do not create separate "summary tables" that drift.

## 7. What the interview is really checking
- Append-only ledger as the source of truth, with balances and schedules as projections.
- Daily interest accrual made idempotent per date, adjustments rather than edits, capitalisation as a logged entry.
- Versioned repayment plans and policy-driven payment application order; overpayment handled explicitly.
- Delinquency and late fees as derived/computed values on dated jobs, with interest behaviour under deferment stated correctly.
- Retroactive rule changes as reversible adjustment batches, and a partitioned, rebuildable ledger at scale.
