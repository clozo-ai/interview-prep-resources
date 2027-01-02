# Design marketplace messaging (buyer-seller chat): the system design interview breakdown

**The prompt:** "Buyers and sellers on a marketplace need to message each other about an order. 30 million monthly users, text plus photos plus an occasional offer card. Design it."

The interview is about **a chat that is scoped by a business relationship** (an order), **abuse controls**, and **an inbox that is not a second social network**.

## 1. Clarify in one breath
- Conversations exist per `(listing or order, buyer, seller)`. They are not general friend chat - the relationship is created and can be closed.
- Message volume is modest per user (tens a day), photos are the heavy part, reads are the important signal (unread counts, "seller replied in 2h").
- Requirements: delivery in under a second when both online, push when not, full history, searchable by order.

## 2. Data model
- `conversation(id, listing_id, order_id, buyer_id, seller_id, created_at, last_message_at, buyer_unread, seller_unread, state)`.
- `message(id, conversation_id, sender_id, kind, text, media_ids, created_at, client_msg_id)` with a unique index on `(conversation_id, client_msg_id)` so a retried send from a flaky mobile connection is deduplicated.
- Order the conversation by a monotonic per-conversation sequence or by `(created_at, id)`; the client sends `client_msg_id` and retries safely.
- Photos go to object storage; the message stores the image id and a thumbnail key, never the bytes.

## 3. Sending path
- Client POSTs the message; the server writes it, updates the conversation's denormalised last-message fields and unread counters, then publishes to a channel for that conversation.
- Fan-out is tiny: at most two participants plus maybe the seller's team inbox. A per-conversation pub/sub channel on Redis or a websocket gateway keyed by conversation id is enough; no need for a global timeline.
- Offline delivery is a pull: on reconnect the client asks for messages after its last seen id - no per-message queue per user needed, the conversation history is the queue.

## 4. Presence and read receipts
- Last-seen heartbeat per user in a fast store with a TTL. "Seen" is a per-participant `last_read_message_id` on the conversation row; unread = count of messages after it.
- Read receipts are updated with a single conditional write and throttled (at most one per few seconds) so a fast scroller does not flood the socket.

## 5. Abuse is the real design problem
- Contacts are opened by buyers to many sellers, so spam is the default failure mode. Controls: a first message can be sent only while an inquiry is active; rate limits per sender per day; block and report per conversation; keyword and image classifiers on first contact; a seller's response-rate score shown to buyers.
- Off-platform leakage (sharing phone numbers to dodge fees) is detected by pattern matching on the text and surfaced to the seller as a nudge, not blocked.

## 6. Notifications
- Two channels: websocket when connected, push otherwise. Push only when the recipient has no active socket on that conversation, and collapse multiple unread messages into one push.
- Quiet hours per user timezone; an email digest for messages unanswered after a few hours.

## 7. Retention and search
- Messages are kept for the life of the order plus a policy window. Search is scoped to a user's conversations - an inverted index keyed by conversation id, or a database full-text index if volume allows.
- Archive closed conversations to cheaper storage but keep them readable in the order view.

## 8. Trade-offs to name
- **Websocket vs polling:** sockets give real-time but cost connections; at this scale a socket gateway with sticky routing and a Redis fan-out is standard, with polling as fallback for restrictive networks.
- **Denormalised unread counters vs computed:** counters are fast to read but need repair jobs; compute from `last_read_message_id` on a schedule to reconcile.
- **Moderation latency vs recall:** classify on send (fast, catches most) and again asynchronously with a heavier model to catch the rest.

## What the interviewer listens for
- Conversations keyed by a business relationship, not a friend graph.
- Idempotent sends via `client_msg_id`.
- Unread handled by a read pointer rather than per-message flags.
- Abuse and off-platform leakage treated as first-class, because that is what makes or breaks a marketplace chat.

**The buyer sends the same message to 40 sellers in a minute. Which controls catch it, and what does the 41st seller see?**
