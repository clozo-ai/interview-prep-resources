# Design live comments for a livestream: the system design interview breakdown

**The prompt:** "Design the live chat next to a livestream: 50,000 viewers, some streams get 10,000 messages a second, everyone sees new messages almost instantly."

The trap is "WebSocket broadcast". The interviewer wants **fan-out cost**, **ordering**, **slow consumers**, and **moderation** in a live system.

## 1. Clarify in one breath
- Read path: every viewer of a stream sees the same recent messages (a per-stream fan-out).
- Write path: messages from viewers, highly skewed and bursty in the first and last minute.
- Semantics: losing a message when a client lags is fine; showing older messages before newer is not. Ordering per stream matters; global ordering does not.
- Retention: chat is ephemeral (last 200 messages in memory); history may persist for replay.

## 2. The shape
1. **Ingest**: each client holds one WebSocket to a gateway pod. Incoming messages are validated (rate limit per user, length) and pushed to a per-stream partition of a log (Kafka topic keyed by stream id).
2. **Fan-out**: a broadcaster service reads the stream's partition and pushes to gateway pods holding subscribers for that stream. Gateway pods keep a registry of stream to connections in Redis with TTL heartbeats, so the broadcaster knows whom to send to.
3. **Per-connection buffering**: each connection has a bounded output buffer (say 100 messages). If a viewer's buffer fills (slow phone), drop the oldest and send a "you missed N" marker. Never let one slow viewer stall the broadcaster.
4. **Ordering**: the stream's single partition gives a total order; the gateway assigns a monotonically increasing sequence per stream and clients render by sequence, dropping anything out of order.
5. **Backfill**: on connect, the client fetches the last 50 messages over HTTP (not WebSocket) so it has context before the live feed starts.

## 3. The interviewer's follow-ups
- **"10,000 messages/sec in one stream."** Batch: the broadcaster coalesces messages into frames of up to 50 every 100ms; that is 100 frames/sec to 50k sockets, still a lot, so shard the fan-out by hashing subscriber ids into groups, one broadcaster consumer per group.
- **"Spam and abuse."** Pre-check in the gateway (per-user token bucket, banned words); a sampled async moderation queue can hide a message retroactively by broadcasting a delete event for that sequence number.
- **"Chat is on mobile networks."** Heartbeat every 20s; reconnect with the last seen sequence number to fetch the gap over HTTP, then resume the socket.
- **"A celebrity joins."** Read-only mode (slow mode: one message per 10s) is a product lever that cuts write load 10x, so mention it.

## The answer that lands
One WebSocket per viewer, a per-stream log for ordering, a broadcaster that knows who is subscribed, bounded per-connection buffers that drop rather than stall, HTTP backfill on reconnect, and moderation as a retroactive delete event.
