# Design a donation platform: the system design interview breakdown

**The prompt:** "Design crowdfunding for nonprofits: campaigns raise money for a cause, donors give any amount, money is held until the campaign succeeds (or goes to the cause immediately), receipts are issued, and refunds are possible if a campaign is cancelled."

The interview is about **money with fees, an all-or-nothing funding threshold, and the ledger that has to reconcile with the payment processor to the cent**.

## 1. Clarify in one breath
- Actors: campaign organiser (nonprofit/individual), donor, payment processor (card, wallet, bank), platform (fees, holds).
- Objects: `campaign` (goal, deadline, all_or_nothing flag, status), `pledge` (donor, amount, processor payment id, status), `payout` (campaign, amount, fee, destination), `refund`, `ledger_entry`.
- Targets: hundreds of donations per second in a viral campaign; the sum of ledger entries equals processor balance; no campaign gets paid twice; refunds after a failed campaign within days.

## 2. Money as a double-entry ledger
- Every money movement writes balanced ledger entries: donor pays → `(processor_cash +, campaign_payable +)`; campaign succeeds → `(campaign_payable -, organiser_payable +)`; payout → `(organiser_payable -, cash -)`. Balances are sums, never updated-in-place fields you mutate; a campaign's raised amount is `SUM(ledger where campaign)` cached for display.
- The processor webhook is the source of truth for "did the charge succeed". Donor-facing "pledge created" is optimistic; only `payment_succeeded` moves money. Store the processor event id; webhook handlers are idempotent on it because processors retry.

## 3. All-or-nothing vs keep-what-you-raise
- Keep-it-all campaigns: charge immediately, payable to the campaign.
- All-or-nothing campaigns: **authorise** at pledge time, capture at deadline only if the goal is met (capture authorisation, not the card again). If the goal isn't met, void the authorisation or refund captures. Authorisations expire (7 days typically), so long campaigns capture/refund instead of auth-only — say which and why.
- The deadline job is the critical section: one finaliser per campaign (a lock on campaign row), compute total from ledger, transition `active → funded | failed`, then enqueue capture or refunds. It must be idempotent — a retry sees the campaign already finalised and exits.

## 4. Fees and payouts
- Platform fee = percentage + fixed per transaction, taken at capture time and recorded as a separate ledger entry (so the receipt shows gross and fee). Payout to the organiser is a separate transfer to their bank account (or periodic payout batch) with its own status; a failed payout (bad account) goes back to `organiser_payable`, not lost.
- Receipts: a receipt record per successful payment, emailed once, immutable. Refund creates a reverse ledger entry referencing the original pledge, with refund reason; partial refunds supported by amount.

## 5. Fraud, disputes and reporting
- Chargebacks arrive weeks later: a dispute opens against a pledge, moves the amount back out of the campaign/organiser payable (or negative balance if already paid out), and flags the donor. Handle negative organiser balance by deducting from the next payout.
- Reporting for campaigns: total raised, unique donors, average gift, overflow from the ledger; the organiser dashboard reads rollups, not the ledger on every request.

## 6. What the interview is really checking
- Double-entry ledger as truth, with processor webhooks idempotent.
- All-or-nothing finalisation as a single idempotent critical section: capture or refund.
- Fee and payout separation; payouts as their own transfer with retry.
- Chargebacks and negative balances.

**Trade-offs to name:** immediate charge (cash early, refunds on failure) vs auth-then-capture (no refund churn, expiring auths); payout on demand vs scheduled batch (cost vs speed); ledger sums for balances (auditable, slower) vs cached counters (fast, can drift); platform holds funds vs processor marketplace split (compliance burden vs flexibility).

## 7. Follow-up that separates candidates
"The deadline passes while a webhook for a $500 pledge is still in flight; the campaign looks failed by $200." Answer: the finaliser should wait a short grace window after the deadline (e.g. 15 minutes) and count `pending` pledges whose authorisation succeeded, or re-check processor status for in-flight payments before deciding. Then finalise once with the lock — a late webhook on a failed campaign triggers a refund instead of a capture.

## 8. The 60-second summary
Pledges create processor charges with idempotent webhooks → balanced ledger entries are the money truth → all-or-nothing finaliser (locked, idempotent, grace window) captures or refunds → fees recorded separately → payouts as separate transfers → disputes reverse ledger entries and deduct from future payouts.
