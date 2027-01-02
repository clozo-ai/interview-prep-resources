# Design an escrow service: the system design interview breakdown

**The prompt:** "Design escrow for a marketplace: the buyer pays, the money is held, and it is released to the seller when the buyer confirms delivery or after a timeout or a dispute."

The interview is about **money that is held, not spent**, **a ledger that always balances**, and **releasing funds exactly once under conflicting signals**.

## 1. Clarify in one breath
- Parties: buyer, seller, platform (fee). An escrow account per transaction holds the buyer's funds until a release condition is met.
- Events that move money: `funded`, `released_to_seller`, `refunded_to_buyer`, `split`, `fee_taken`.
- Targets: the ledger always balances to the cent, no double release, every movement is auditable.

## 2. Double-entry ledger first
- Accounts: buyer funding source, escrow account (per transaction), seller payable, platform revenue, refund clearing.
- Every movement is a journal entry with debit and credit lines that sum to zero, an idempotency key and a reference to the business event. Balances are a projection of entries, never edited directly.
- An escrow account's balance is what is held. Released amounts move from escrow to seller payable; a payout to the seller's bank is a separate later step.

## 3. State machine per transaction
- `created -> funded -> (released | refunded | split) -> closed`, plus `disputed` as a parallel state that blocks auto-release.
- **Release needs exactly one winner:** the transition out of `funded` is a conditional update on state and version, and the journal entry is written in the same transaction with a unique key derived from the transition. A retried release finds the existing entry and returns it.
- Auto-release after delivery + N days is a scheduled job that checks the state machine and the absence of an open dispute before releasing.

## 4. Funding and payment provider realities
- Buyer payment goes to the platform's merchant account; the provider's webhook confirms capture and the ledger records `funded`.
- Webhooks can be duplicated or arrive out of order: process by provider event id, and if a refund webhook arrives before the funding webhook, store the event and apply it when funding lands.
- Chargebacks after release are a recovery problem: the platform debits the seller payable (possibly negative) and records the chargeback as its own entry set.

## 5. Disputes
- A dispute freezes auto-release and opens a case; the case collects evidence from both sides and a resolver issues a decision: full refund, full release, or a split.
- A split writes two journal entries (to buyer, to seller) in one ledger transaction so partial states are impossible.
- Dispute decisions are idempotent by case id; a second decision is rejected, not re-applied.

## 6. Payouts and reconciliation
- Seller payouts batch released balances into payout runs, each with its own idempotency key and provider transfer id; a payout never exceeds the seller's available balance in the ledger.
- Daily reconciliation compares the ledger's provider clearing balance against the payment provider's settled balance and raises a break for any difference, with the offending entries attached.

## 7. Trade-offs to name
- **One ledger vs per-tenant ledgers:** one ledger is simplest and reconciles in one place; per-tenant partitions scale and let a tenant be exported separately.
- **Synchronous release vs batch release:** synchronous feels instant and touches the ledger on the request path; batch release is easier to audit and throttle.
- **Platform as merchant of record vs pass-through:** as merchant, disputes and chargebacks are the platform's; pass-through shifts them but complicates refunds.

**The one line to land:** escrow is an append-only double-entry ledger under one state machine per transaction, where the state transition and the journal entry commit together so money moves exactly once.
