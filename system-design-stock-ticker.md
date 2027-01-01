# Design a real-time stock ticker: the system design interview breakdown

**The prompt:** "Design the live price feed behind a trading app: 5,000 symbols, 100,000 traders watching at market open, prices update many times a second."

The trap is "push every trade to every client". The interviewer wants **conflation**, **fan-out**, and **what the client is allowed to see**.

## 1. Clarify in one breath
- Exchanges publish trades and quotes over a feed; your service ingests and fans out to apps.
- Clients care about the **latest** price, not every tick. Intermediate prices may be dropped: conflation.
- Per-symbol ordering matters (never show an older trade after a newer one).
- Market data licensing: who may see which depth of book; usually only top-of-book to retail.

## 2. The pipeline
1. **Ingest**: one connector per exchange, appending ticks to a per-symbol partition of a log (Kafka, keyed by symbol). Sequence numbers per exchange are kept for gap detection; on a gap, request a snapshot re-sync from the exchange.
2. **Normalise**: map exchange symbols to canonical ids, convert to a common tick schema, drop odd lots if the product does not show them.
3. **Conflate**: a stateful stream job keeps the latest tick per symbol and emits it at most every 100ms per symbol. This cuts fan-out by the tick rate (often 100x for liquid names).
4. **Fan-out**: clients connect over WebSocket and **subscribe** to the symbols in their watchlist (15-30 symbols typically). Gateway pods hold subscription registries; a broadcast service routes each conflated tick only to pods with subscribers.
5. **Snapshot + stream**: on subscribe, send the last snapshot for the symbol (from a small in-memory cache), then deltas. Every message carries the exchange sequence number so a client can detect a gap and re-subscribe.
6. **Throttle per client**: coalesce all subscribed symbols into one frame every 250ms; a client watching 30 symbols gets at most 4 frames a second, not 30 streams.

## 3. What they push on
- **"Market open spike."** Conflation and per-client coalescing are the answer; capacity is sized on frames/sec, not ticks/sec.
- **"Slow client."** Bounded buffer; when full, drop the oldest delta and mark the symbol stale so the UI can grey the price.
- **"After hours / halt."** A symbol state feed (open, halted, closed) rides the same subscription; the app greys out a halted symbol.
- **"Charts need history."** Historical bars are a separate read path (time-series store, pre-aggregated 1m/5m candles), never fetched per tick.

## The answer that lands
Exchange connectors into per-symbol partitions, conflate to the latest price every 100ms, fan out only to pods with subscribers, snapshot then deltas with sequence numbers, and per-client frame coalescing so the load scales with watchers rather than ticks.
