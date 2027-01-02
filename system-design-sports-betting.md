# Design a sports betting platform: the system design interview breakdown

**The prompt:** "A sportsbook takes bets on 200,000 events a year. Odds change every few seconds before kickoff, 500,000 users bet at the same time on a Saturday, and every bet must settle correctly within minutes of the final whistle. Design it."

The interview is about **a price that moves while you bet**, **settlement that must be exactly right**, and **ledger money, not balances in a column**.

## 1. Clarify in one breath
- An **event** (a match) has **markets** (winner, over/under) and each market has **selections** with current **odds**.
- A **bet slip** holds one or more selections, a stake, and the odds **accepted at the moment the bet is placed**.
- A **settlement** consumes the event result and pays or voids every open bet on it.
- Money is a **ledger**: every movement is double-entry, so balances are sums, never a number mutated in place.

## 2. Accepting a bet is a conditional write on the price
- The bet request carries `(event, market, selection, odds_expected, stake)`.
- Accept only if the current odds are at least as good as expected: `UPDATE market SELECTION odds WHERE id=? AND odds <= expected` (price moves are versioned per market with a `odds_version`).
- A bet is accepted at the **version it was priced at**; store `odds`, `odds_version` on the bet row. If the price moved adversely between screen and click, the slip is rejected with the new odds and the user confirms again - not silently repriced.
- If the market is suspended (goal being checked), `state='suspended'` rejects the bet with a clear code.

## 3. Liability is a running total, checked before acceptance
- The book has a max payout per market and a liability ceiling: before accepting, read `liability(market, selection)` from a counter row and accept only if `current + potential_payout <= cap`.
- The liability update is in the same transaction as the bet insert (`UPDATE liability SET open = open + ? WHERE ... AND open + ? <= cap`), so two simultaneous bets cannot jointly breach the cap.
- Shard by `market_id` for the accept path: a Saturday hot market is one shard and a tiny set of counter rows. This is why the live accept path does not touch the user ledger synchronously beyond a hold.

## 4. Money: hold at bet, settle at result
- Placing a bet writes a ledger hold (stake moved from available to reserved) - two entries, one transaction, keyed by `bet_id` so a retried request cannot double-debit.
- Settlement writes the result entries: win = return stake + winnings, place = stake back, void = stake back. Each entry carries `bet_id` and `settlement_id`, and a unique constraint on `(bet_id, type)` makes a re-settled bet a no-op.
- The user balance is a projection updated in the same transaction as the entries; a nightly job recomputes balances from the ledger and alerts on any difference.

## 5. Odds feed and updates
- Odds come from a feed (a provider or a trading model) as deltas; the ingest service validates monotonic version numbers, drops stale ones, and writes the new odds plus a `market_odds_history` append.
- Push to clients over websockets, coalesced per market every 500ms - the screen shows the last accepted version, and the bet API is the authority anyway.
- Suspensions are a market state change with a TTL (auto-resume after 30s if the feed does not resume explicitly), so a stuck suspension cannot lock a market forever.

## 6. Settlement is a batch keyed by the result
- The result service emits `event_result(event_id, version, outcome)`; the settler takes it, closes the market, and enqueues settlement per market partition.
- Each worker settles bets in chunks of a few thousand, writing ledger entries and marking `bet.state='settled'` with the result version. It is safe to run twice: the unique `(bet_id, type)` entry is the guard.
- Cash-out (early settlement) is a separate priced product: a quote row with a TTL, accepted by a conditional update on `bet.state='open'` so it cannot race with a normal settlement.

## 7. Reporting and edges
- Live liability and exposure dashboards read replicas or in-memory counters; P&L reads the ledger warehouse.
- **Void and partial void** (a player withdraws before kickoff) are additional result versions that settle only affected markets.
- **Audit**: every odds version, suspension, bet acceptance and settlement is append-only - a dispute is answered from the log, not from logs of the app.

## 8. What the interviewer is listening for
- "Bets are accepted against an odds version with a conditional update; a moved price is rejected and re-confirmed."
- "Liability is a counter checked in the same transaction as the bet insert, sharded by market."
- "Money is a double-entry ledger keyed by bet id, so retries and re-settlements are idempotent."
- "Settlement is a batch per result version with an append-only audit trail."
