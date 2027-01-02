# Design a real-time stock watchlist: the system design interview breakdown

**The prompt:** "An investing app lets 10 million users keep watchlists of up to 200 symbols and shows live prices for the symbols on the screen, with alerts when a symbol crosses a threshold. Design it."

The interview is about **fan-out of a few high-volume market-data streams to many connections**, **which symbols a user is actually looking at**, and **alerts that must fire once**.

## 1. Clarify in one breath
- Market data arrives from exchanges/vendors as a stream of ticks (symbol, price, volume, ts). Some symbols (indexes, mega-caps) are far hotter than others.
- A user sees 20-50 symbols at once, all in their watchlist of up to 200; alerts can watch any of them.
- Price display can be a second or two stale; alert crosses should be sub-second. Order placement is out of scope.

## 2. Separate the price store from the fan-out
- Latest price per symbol lives in memory (or Redis) keyed by symbol: `price(symbol -> {last, bid, ask, ts})`. The tick stream is the only writer.
- Fan-out is **per-symbol subscription, not per-user**: a fan-out service holds `symbol -> set of connections` and pushes each tick only to connections subscribed to that symbol. This is the inverse of the usual feed pattern and is the core insight.
- The app tells the server which symbols are visible in the viewport, not the whole watchlist. Hidden watchlist rows are refreshed from a snapshot on scroll.

## 3. Coalesce and conflate
- Conflate ticks: keep only the latest price per symbol per 250 ms window per connection. A client cannot render 5,000 ticks a second anyway, and conflation cuts bandwidth by an order of magnitude.
- Batch updates into one message per connection per window (a map of symbol -> price).
- Snapshots on connect: the client gets a WebSocket snapshot of all watchlist symbols first, then deltas.

## 4. Alerts are evaluated server-side, once
- `alert(id, user_id, symbol, direction, threshold, state, triggered_at)` whose transition is a conditional update `WHERE id=? AND state='armed'` - so exactly one tick wins and the alert fires once.
- The evaluator subscribes to the symbols that have at least one armed alert; it is a separate consumer of the same tick stream, so price display and alerts do not compete.
- Crossing logic uses last traded price and triggers on transition (not on every tick above the threshold). Idempotent notification: pushing the fired alert is retried from the state row.

## 5. Scaling and ordering
- Partition the tick stream by symbol so one symbol's ticks are processed in order by one worker; any interested subscriber reads that partition.
- The WS gateway is stateless apart from its connection table; a gateway restart drops connections, clients reconnect and re-snapshot. Use a ring buffer per symbol so a reconnecting client can catch up from `last_seq`.

## 6. Trade-off to name
- **Staleness vs cost**: pushing every tick is freshest and most expensive; pushing conflated updates every 250 ms is visually identical for a human and far cheaper. For a trading screen where a delayed price is dangerous, show the tick timestamp in the UI so the user knows freshness.

Full breakdown in the repo: `system-design-stock-watchlist.md`.

**A user scrolls a 200-symbol watchlist quickly. Which messages does the server send, and how does the design avoid subscribing to all 200 symbols for every user?**
