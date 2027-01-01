# Design an expense-splitting app: the system design interview breakdown

**The prompt:** "Design an app like Splitwise. People in a group add expenses; the app shows who owes whom. Settlements must never double-count or lose a cent."

The shape is **an append-only ledger of expenses and settlements, balances derived from it, and a settle-up algorithm that is a suggestion, not a transaction**.

## 1. Clarify in one breath
- Expenses: payer, amount + currency, split type (equally, exact amounts, percentages, shares), participants, group or 1:1, optional receipt.
- Settlements: a payment from A to B that reduces what A owes.
- Correctness: balances must always sum to zero per group; money is integer minor units (cents) - never floats; multi-currency needs a rate captured at expense time.
- Scale: read-heavy (every group open shows balances), writes are modest. The hard parts are rounding, concurrency and multi-currency, not QPS.

## 2. The ledger is append-only
- Two record types: **expense** `(id, group_id, payer, amount_minor, currency, split_rule, shares[], created_at, deleted_at)` and **settlement** `(id, group_id, from, to, amount_minor, currency, created_at)`.
- Editing an expense does not UPDATE in place: write a new version (or a reversal + new entry) linked to the original, so history is auditable and a stale client's edit is detectable via a version number.
- Balances are **derived**: for each member, `paid - owed`. Recompute for a group on read (a group has tens to hundreds of expenses, trivial) or maintain a cached balance row updated in the same transaction and rebuildable from the ledger. Say which and why.
- Deleting = soft delete with a tombstone; a deleted expense leaves the ledger but drops out of balances.

## 3. Rounding is where the bugs live
- Splitting 100.00 three ways: 33.34 / 33.33 / 33.33. Compute in minor units, give the remainder cents to the first N participants (deterministic order by user id) so the parts always sum exactly to the total.
- Percentages: `floor(total * pct)` then distribute left-over cents the same way; never round each share independently to the nearest cent.
- Multi-currency: store each expense in its original currency **and** the converted amount with the rate and rate timestamp; balances per currency, converted only for display, never re-converted when the rate moves.
- Assert invariant in tests: for every group, `sum(balances) == 0` after any sequence of adds, edits, deletes, settlements.

## 4. Settling up: simplify debts
- Given net balances, the suggestion is: match the largest debtor to the largest creditor, pay `min(debt, credit)`, repeat. That produces at most n-1 payments and is good enough; the exact minimum-payment problem is NP-hard, so say the greedy is a heuristic.
- The settlement suggestion is **not** a ledger entry. Only when a user marks "paid" does a settlement record get written with an idempotency key generated on the client, so a double tap creates one settlement.
- Partial settlements are allowed; the balances simply shrink toward zero.

## 5. Concurrency and sync
- Add-expense and add-settlement requests carry the client-generated UUID as the idempotency key; retries after a flaky mobile network are safe.
- Optimistic UI: the client applies the change locally with the UUID, reconciles on sync; the server rejects a conflicting edit by version.
- Activity feed per group is the event log in order; a push notification goes to members on new expense/settlement.
- Offline: queue mutations locally and replay with the same UUIDs on reconnect.

## 6. Follow-ups you should expect
- *"What if someone is in two groups and one holds a debt against another?"* Debts are per group by default; cross-group netting is a separate feature computed from per-user balances, and only if users opt in.
- *"How do you handle a currency change in a group?"* Balances are kept per currency; the display currency is a view, and settlements are accepted in any currency with an explicit conversion shown before confirming.
- *"Someone disputes an expense."* Comments on the expense, and the edit history shows who changed it when. Nothing is hard-deleted.
- *"Exports and reports."* The ledger is the source: monthly summary and CSV export are pure functions of it.
- *"A popular group with 5 years of expenses."* Balances stay O(members) because they are derived, not stored per pair; the ledger is indexed by (group_id, created_at), and old years can be archived once settled.

## 7. What good sounds like
"Expenses and settlements are append-only rows in minor units; balances are derived as paid minus owed per member and always sum to zero. Splits use integer maths with deterministic remainder distribution, multi-currency stores the original amount and captured rate. Settle-up pairs largest debtor with largest creditor greedily and writes a settlement only when the user marks it paid, keyed by a client UUID so retries are idempotent."
