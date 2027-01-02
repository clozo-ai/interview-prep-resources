# Design a live sports scoreboard: the system design interview breakdown

**The prompt:** "Millions of fans follow a match in real time. Every point, substitution and clock tick must reach phones within a second, in order, and the same match can have 200,000 viewers at once. Design it."

The interview is about **fan-out of a small, strictly ordered stream**, **fan-out to millions over connections**, and **what happens when a device missed an update**.

## 1. Clarify in one breath
- Producers: a handful of **scorers** (officials, or a data feed) send events per match — a few per minute, bursty.
- Consumers: read-only viewers, mostly on phones, 200k per match, millions across matches.
- Hard requirements: **ordering per match**, sub-second delivery to most viewers, everyone converges to the same state, and no event is lost.
- It is not a chat: writes are tiny and rare; reads are huge and cheap.

## 2. The data model is the state machine of a match
- `match_state(match_id, version, score, clock, period, status, updated_at)` — versioned, **last-writer by version** — and an append-only `match_events(match_id, seq, event_type, payload, ts)`.
- Every produced event has a **monotonic `seq` per match**. State is derived: the current state is the fold of the event log. Keep both: log for audit and replay, snapshot for fast reads.
- A scorer's client is not trusted — the **server assigns `seq`** under a per-match lock/transaction, so two scorers cannot interleave out of order. Idempotency key per event so a retry does not double-count a goal.
- A late/duplicate event is rejected if `seq <= current`; out-of-order delivery to clients is fixed by always sending the whole current state with the new version, not a delta to apply blindly.

## 3. From scorer to the fan-out hub
- Scorer → **ingest API** (auth, validate, assign seq, persist in a transaction) → publish to a **per-match topic/stream** (Kafka partition keyed by match_id so ordering per match is preserved).
- A per-match **state service** consumes the stream, updates the snapshot, and pushes "new state version" notifications.
- **Do not let scorers write to a broadcast fan-out directly** — they are the rarest and most fragile clients; they call one endpoint and go.

## 4. Fan-out to 200,000 viewers
- Viewers hold a **persistent connection** (WebSocket) to a gateway. The gateway subscribes to only the matches the user is watching — **subscription, not broadcast-all**.
- **Pub/sub tier** between state service and gateways (Redis pub/sub, a stream, or a message bus): state service publishes `match_state(match_id, version, payload)` — every gateway with a subscriber gets it and pushes to its connections.
- **State push, not deltas**: send the full compact state (≈ a few hundred bytes). Idempotent by version — a client that receives version 7 twice ignores the second. This sidesteps ordering, resend and missed-message problems in one decision.
- **Fan-out math**: 200k viewers ÷ 2,000 per gateway ≈ 100 gateway instances; each gateway's inbound is one copy per subscribed match, outbound is per connection. That is the number that proves you understand the shape.
- **Fallback to polling**: clients that lose the socket go to a **long-poll or 1-s poll of a cached snapshot** (CDN/edge cache by `match_id`, `Cache-Control: max-age=1`) so a thundering herd on reconnect does not hit the DB.

## 5. Clock, ordering and the "did I miss anything" problem
- Each pushed message carries `match_id, version, state`. A client that sees a gap (`version 9` when it had 7) just waits for the next full state — because state is complete, there is nothing to replay.
- **Reconnect**: client sends `last_version`, gets the current state immediately (from cache), and resumes. No per-client buffers on the server side — that is what keeps the gateway stateless enough to restart.
- **Clock**: the match clock is server-authoritative; send the state plus `server_time` and let the client tick locally between updates rather than sending every second of clock — or a 1 Hz heartbeats is cheap enough; say which you chose and why.
- **Stale-controller protection**: if two scorers edit at once, the lower seq loses and the UI refreshes; if a scorer's connection drops, its unsent events are retried with the same idempotency key.

## 6. Failure and scale details worth naming
- **A gateway dies**: clients reconnect via load balancer to another one, send `last_version`, get current state from the cache. Connections are not sticky state.
- **The state service dies**: the stream is durable and partitioned by match; another consumer resumes from the committed offset. Match state is small enough to rebuild from the event log + last snapshot.
- **Hot match**: one final can be 90% of traffic. Scale gateways horizontally per match, and shard pub/sub channels by match; the cache absorbs the reconnect stampede.
- **Backpressure**: if a viewer's socket is slow, drop intermediate states and send only the latest — full-state messages make this safe (coalescing).
- **Historic replay / VAR**: the event log lets you reconstruct the match timeline for a review; the live feed stays on the snapshot.

## 7. What separates a strong answer
Per-match monotonic `seq` assigned by the server (not the scorer), a durable per-match stream that preserves order, **full-state pushes with a version instead of fragile deltas**, a gateway tier that subscribes per match rather than every gateway getting every match, a cached snapshot for reconnects and poll fallback, and the arithmetic that shows how many gateways 200k viewers need. That is the difference between "WebSockets" and a scoreboard that does not flicker during a final.
