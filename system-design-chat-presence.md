# Design chat presence (online / typing / last seen): the system design interview breakdown

**The prompt:** "Design the presence system for a chat app — who's online, who's typing, and when someone was last seen — for 50 million users."

The trap is "a boolean in the database, updated on login". The interviewer wants **heartbeats, fan-out to friends, and the scale cost of everyone seeing everyone**.

## 1. Clarify in one breath
- Presence states: online, away, offline + last seen timestamp; plus ephemeral "typing…" signals.
- Scale: 50M daily users, ~10M concurrent at peak, average 200 friends — so a state change fans out to ~200 watchers.
- Freshness: "online" can lag by 30–60s; last seen is best-effort and privacy-controlled.
- Requirement: presence must never be the reason a message fails to send.

## 2. Heartbeats and the presence store
- The client sends a **heartbeat every 20–30s** over the existing websocket connection, not a separate HTTP call.
- Presence is stored in an in-memory store (Redis) with a **TTL** on the key: `presence:{user_id} = {state, conn_id, ts}` with TTL ~60–90s. No cron to mark people offline — the key simply expires.
- On disconnect, the gateway writes an explicit offline record with last_seen (best effort); TTL expiry covers crashes.
- Multiple devices: keep a small set of connections per user; online if any connection is alive; last_seen is the max over connections.

## 3. Fan-out: who needs to know
- Keep a **subscription map**: for each user, the set of friends currently watching them (those with the chat list open). Only fan out to watchers, not all 200 friends.
- A gateway handling a heartbeat only publishes an event when the state actually *changes* (offline→online), not on every heartbeat. Heartbeats just refresh the TTL.
- Presence events go through a pub/sub per user shard; gateways subscribe for the users whose chats are open on their connections.
- **Typing indicators** are ephemeral: no storage, publish to the conversation's subscribers, expire after 5s, rate-limit to one per user per 3s so it doesn't spam.

## 4. Scale and the parts people forget
- **Sharding by user + gateway affinity**: the gateway that holds the connection is the source of truth for that user.
- **Thundering herd:** a popular user coming online shouldn't blast 10k watchers — batch updates per 1s window per watcher.
- **Last seen** is written on state change only (not every heartbeat) and stored in a normal database row; it is read rarely and must respect privacy settings (everyone / friends / nobody).
- **Mobile push:** app in background counts as "away" after N minutes without heartbeat; don't show a phone user as online while the app is suspended.

## 5. Follow-ups you should expect
- *"What if the Redis node holding a user dies?"* Presence is soft state: TTL keys are rebuilt by the next heartbeat (within 30s), and clients fall back to showing "last seen" rather than blocking the chat.
- *"How do you handle a user with 5 devices?"* Connection set per user; online if the set is non-empty; a disconnect removes only that connection id.
- *"Why not compute presence from the websocket registry directly at read time?"* You can for one user, but fan-out needs a single event per state change; reading a registry per watcher multiplies read load.
- *"How do you test it?"* Load test with 1M simulated websocket clients heartbeating, measuring fan-out events/sec and gateway CPU, plus a chaos test that drops gateways.
- *"Privacy?"* Users can hide last seen and online status — filter at fan-out, not at the client.

The answer that lands: TTL heartbeats over the websocket, state-change-only events fanned out through a subscription map, ephemeral typing signals, and last seen treated as soft state written on transitions.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=chat-presence)*
