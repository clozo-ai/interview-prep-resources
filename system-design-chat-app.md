# Design a chat app (WhatsApp-style): a system design interview breakdown

"Design WhatsApp" is the second-most-asked system design question after "design a URL shortener", and it is a harder one because the core of the answer is a **long-lived connection**, not a request/response API. Here is the breakdown in the order an interviewer expects.

## 1. Requirements

Functional:

- One-to-one messaging, delivered in order.
- Group chats (say, up to 500 members).
- Online/offline: messages sent to an offline user are stored and delivered when they come back.
- Delivery receipts: sent, delivered, read.
- Optional: media attachments, presence ("typing...").

Non-functional:

- **Low latency:** a message should reach the recipient in well under a second while both are online.
- **At-least-once delivery, with client-side de-duplication** - losing a message is worse than a duplicate.
- 50 million concurrent connections; 1 billion messages a day (~10k/sec average, 100k/sec at peak).
- Horizontal scale: no single server owns a user's connection permanently.

## 2. The core difference: push, not pull

A REST API cannot push. The phone has to hold an open connection to a server, and the server writes messages down that connection:

- **WebSocket** (or a raw TCP/MQTT protocol on mobile): bidirectional, one connection per online device.
- Each user has one or more active sessions, one per device (phone, web, desktop).
- The connection server (gateway) keeps a map `user_id -> [connection ids]`, and routes frames to the right gateway.

This is the single point most candidates miss: the hard part is not storage, it is tracking who is connected to which server, and what to do when that server dies.

## 3. API and message flow

    POST /messages        {"to": "...", "chat_id": "...", "client_msg_id": "...", "body": "..."}
    (or the same frame over the WebSocket)

Send path:

1. Client sends the message with a **client-generated message id** (UUID). Retries reuse the same id, so the server can de-duplicate.
2. The message goes to the sender's gateway, which looks up the recipient's gateway(s) in a registry (Redis or an in-memory directory synced through a service-discovery layer).
3. The recipient's gateway pushes the frame down the open WebSocket and sends an ack back to the sender.
4. If the recipient has no live connection, the message is persisted and a push notification wakes the phone.

Receive path on reconnect: the client asks "give me everything after `last_seen_seq`" - which is why each chat needs a monotonically increasing sequence number.

## 4. Storage

    messages(chat_id, seq, sender_id, client_msg_id, body, created_at)     -- per-chat ordering
    chats(chat_id, type, member_ids, last_seq)
    receipts(chat_id, user_id, last_delivered_seq, last_read_seq)
    outbox(user_id, chat_id, seq)                                            -- undelivered messages

- Partition by `chat_id` (or a hash of the pair for 1:1). One chat's messages live on one shard, which makes `seq` easy to allocate per chat.
- `client_msg_id` with a unique index gives idempotent writes for free.
- Receipts are just high-water marks, not one row per message - this is how you avoid an explosion of receipt rows.
- Keep recent messages in a hot store (Redis or a wide-column store like Cassandra); older ones can move to cheaper storage.
- Media goes to object storage; the message body holds only the URL.

## 5. Ordering and delivery guarantees

- **Per-chat sequence numbers** (`seq`) allocated by the chat's owner shard give a total order per chat, which is all the UI needs. Global ordering is not required and not worth paying for.
- **At-least-once:** the server acks the sender only after persisting the message (or after the recipient's gateway acked). If the ack is lost, the client retries with the same `client_msg_id` and the server returns the original `seq` instead of creating a duplicate.
- **Dedupe on the client** as well: keep a set of recent message ids per chat.

## 6. Presence and "typing..."

Presence is high churn and low value: do not store every heartbeat in the database. Keep it in Redis with a TTL (e.g. `online:{user_id}` expiring in 30 s, refreshed on ping) and fan out "user is online" to the contacts who are subscribed to it - and only while a chat with them is open.

## 7. Groups

- Group = a `chat_id` with a member list. Sending to a group is fan-out: write the message once to the group's shard, then push it to the gateways of the connected members.
- For large groups (thousands+), do not fan out on write to every device; instead write once and let each member's gateway pull the gap when they connect ("sync from seq").
- Membership changes: joining only sees messages after their join point unless you backfill.

## 8. Failure modes

- **Gateway dies:** every client on it reconnects to another gateway, resumes from `last_seen_seq`. Make reconnect cheap: exponential backoff with jitter, and a resume endpoint that returns a batch of missed messages.
- **Registry stale:** recipient is shown as connected to a dead gateway. The push times out, so fall back to storing the message in the outbox and let the recipient pull on reconnect. Always have the outbox as the source of truth, not the live connection.
- **Duplicate delivery on retry:** handled by `client_msg_id`.
- **Thundering herd on a push notification storm:** batch and collapse notifications per device.

## 9. End-to-end encryption (the follow-up that separates candidates)

Real WhatsApp encrypts the message so the server cannot read it (Signal protocol). That changes two things: server-side search and spam filtering need client-side work, and group messages need per-member encryption keys - the message is stored encrypted once per member. You do not need to design the protocol, but you should say what it would break in your design.

## 10. What to say in the first five minutes

Requirements and scale -> the WebSocket gateway and its registry -> message path (send, ack, persist, push, outbox) -> per-chat sequence numbers and receipts -> storage partitioning -> failure of a gateway -> follow-ups (groups, presence, encryption). That covers a 45-minute interview, and every follow-up has a door to go through.

---

*This guide is part of the [Interview Clozo](https://interview.clozo.ai/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-19) interview-prep resources. For 2,500+ interview questions with worked answers, see the free library: https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-19*
