# Design a freelancer marketplace with milestone payments: the system design interview breakdown

**The prompt:** "Design a marketplace where clients hire freelancers on short projects. Money is held in escrow and released per milestone. Disputes happen. Design it."

The interview is about **matching demand to supply in a market with no inventory**, **money held on behalf of two parties**, and **a dispute path that is not a refund button**.

## 1. Clarify in one breath
- Actors: client, freelancer, platform (escrow + fee), payment processor, dispute resolver.
- Objects: `gig` or `job`, `proposal` (with bid), `contract`, `milestone` (amount, acceptance criteria, state), `escrow_ledger`, `deliverable`, `dispute`.
- Targets: a contract is agreed once and its terms are immutable; every payment is traceable to a milestone; a dispute never moves money twice.

## 2. Contracts are snapshots, not references
- When a client accepts a proposal, write a contract that copies the scope, price, currency, milestones and fee at that moment. The job listing can change afterwards; the contract cannot. Store the version of the fee schedule used, because the platform's take rate changes.
- Milestones are the unit of work and money: each has amount, acceptance criteria and an ordered state machine `pending -> funded -> submitted -> accepted -> released`, plus branches `rejected`, `disputed`, `cancelled`.

## 3. Escrow is a double-entry ledger
- Clients fund a milestone: the processor charges the client and the platform records a liability (`escrow_payable` to freelancer X, contract Y). Release moves it to payable to the freelancer and triggers a payout; refund reverses it to the client.
- Every ledger entry references the milestone and an idempotency key derived from `(milestone_id, action, attempt)`. A processor timeout is `unknown`, resolved by querying the processor, never by retrying blindly.
- Hold funds only per milestone, never the whole contract: it reduces authorisation limits, and the funding that does not exist yet cannot be spent.

## 4. Acceptance and disputes
- A submission starts a review clock (e.g. 7 days). Its expiry auto-accepts, which is a convenience for the freelancer and a trap for a distracted client — so the reminders matter more than the timer.
- A rejected milestone goes back for revision (an agreed number of rounds). A dispute freezes the milestone in `disputed`: neither side can accept or withdraw, and the resolver chooses full release, full refund, or a split that is two ledger entries.
- Evidence for the dispute is the deliverable versions (content-addressed, immutable) and the message thread. Never overwrite a deliverable — a new version with a timestamp is the record submitted.

## 5. Search and matching
- Search is a read model: freelancer profiles, skills taxonomy, past outcomes (on-time %, dispute rate). Do not rank purely on price; new freelancers need an exploration slice or the market starves.
- Incoming jobs fan out to matching freelancers through a notification digest built from the read model, not from scanning every profile.

## 6. Payouts and taxes
- Payouts are batched per freelancer and period, with holdbacks for disputes, and a ledger entry per payout. W-9/1099 or VAT data hangs off the freelancer and the contract, and a payout method change is an effective-dated record so old payouts can be explained.

**Trade-offs to name:** per-milestone escrow (cash on hand is smaller) vs full-contract escrow (simpler UX, more authorisation); auto-accept on timeout (protects freelancers) vs manual (protects clients); open bidding (more choice) vs curated invites (better matches).

## 7. Follow-up that separates candidates
"The processor times out on a milestone release and the freelancer shouts at support, while finance's report shows the money as paid twice." Answer: the payout job lists pending entries once and records `in_flight` with the idempotency key; a reconciliation job queries the processor by that key and settles the true state, so duplicate rows collapse to one ledger entry.

Full breakdown in the repo: `system-design-freelancer-marketplace.md`.
