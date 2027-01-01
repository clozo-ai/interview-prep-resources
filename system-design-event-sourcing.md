# Design an event-sourced ledger: the system design interview breakdown

**The prompt:** "Design the accounting core for a wallet: every balance change must be auditable, nothing may be lost, and you must be able to answer 'what was this account's balance at 3 p.m. on Tuesday?'"

The interview is about an append-only log as the source of truth, projections as disposable caches of it, and how you stay exactly-once on top of an at-least-once world.

## 1. Clarify in one breath
- The event log is the **source of truth**; balances, statements, search are derived read models.
- Writes are per-account transactions: "credit 500 to A, debit 500 from B" is one command on one aggregate.
- Reads are many and must be fast (one-row lookup), writes must be correct.
- Events are permanent: an audit trail, not a mutable row.

## 2. The shape that survives the follow-ups
1. **Events are facts in the past tense**: `AccountOpened`, `MoneyDeposited`, `MoneyWithdrawn`, `TransferDebited`, `TransferCredited`. Each has `account_id`, `event_id` (UUID), `version` (per-stream sequence), `occurred_at`, `recorded_at`, `amount`, `currency`, `idempotency_key`, `causation_id`.
2. **One stream per account.** Append a new event with `version = current + 1`. Optimistic concurrency: the insert `UNIQUE (account_id, version)` is the lock. Two concurrent transfers: one wins, the other reloads and retries — that is how double-spend is avoided without row locks held across the request.
3. **The aggregate is replayed state.** To handle a command, load the account's events (or a snapshot + events after it), validate (no going negative, currency matches), decide, append. Decision and append in one local transaction.
4. **Projections are separate and disposable.** A consumer reads the log and writes `balances` (one row per account) and `transactions` (the statement view). If it falls behind, replay; if it is wrong, drop and rebuild. Never write the balance directly from the command handler.
5. **Snapshots** every N events (every 200) so replay stays bounded. A snapshot is just a cache — you can always be rebuilt from the log.

## 3. The hard parts the interviewer is looking for
- **Exactly-once is an illusion; idempotency is real.** Consumers store the last processed `event_id`/offset per stream (in the same transaction as the projection write) and ignore duplicates. Commands carry an `idempotency_key` so a client retry does not append a second event: look up the key in a `commands` table first.
- **Order per account, not globally.** Partition the log by `account_id` (Kafka key). Events for one account are strictly ordered — that is all the ordering a balance needs. A global event_id gives you uniqueness, not order.
- **No deletes, no updates — correct events instead.** A wrong debit is fixed with a compensating `MoneyRefunded` event that points at the original via `causation_id`. The ledger is the story of what happened, including mistakes.
- **"Balance at a time" is a fold, not a lookup.** `SUM(amount) WHERE account_id = A AND recorded_at <= T` over the log (or a period-close snapshot + events after). Say "recorded_at is when we knew it; occurred_at is when it happened" — an accountant will ask which one you mean.
- **Schema evolution.** Events are forever, so they need a version/tag and upcasters: old events are read into the current shape on load. Never rewrite the log.
- **Contention hot spots.** One account per day is fine; a hot account (a clearing account) gets a lot of events. Options: sequence of small streams (per-day buckets) or a single writer per hot account.
- **Audit is free, and that is the point.** Who changed what, when, and from which command is in the log. Reconciliation against a bank statement reads the log, not the balance table.

## 4. The alternatives to name
- **CRUD with an audit table**: simpler, fine until you need history-aware reads and the audit table drifts from the balance.
- **Event sourcing**: more machinery (projections, replays, versioning), pays off when history and auditability *are* the product, as in a ledger.

## 5. Failure modes worth naming
- Duplicate consumer delivery → idempotent projection write keyed on `event_id`.
- Projection lag → balance reads can be stale by seconds; either read your own writes from the log for the writer's own screen, or track `expected_version` and wait.
- Projection bug → replay into a new table, swap.
- Concurrent commands → optimistic concurrency on `(account_id, version)`; loser retries.
- Missing events after a crash → outbox: the event append and the publish-to-relay marker are in the same DB transaction.

## 6. The 60-second version
"One append-only stream per account, events in the past tense with a per-stream version; the unique constraint on (account_id, version) is the optimistic lock that stops double-spend. The command handler replays the aggregate (snapshot + events) and appends in one transaction via an outbox. Balances and statements are projections built by idempotent consumers that record the last event_id they applied. Snapshots bound replay. Wrong events are corrected with compensating events, never edits. Balance-at-time is a fold over the log."
