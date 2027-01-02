# Design an email client: the system design interview breakdown

**The prompt:** "Design a web and mobile email client for 10 million users. A user has several mailboxes, 100,000+ messages, reads on two devices, sends mail with attachments, and wants search. Design it."

The interview is about **syncing a huge read-mostly mailbox to many devices**, **sending without duplicates**, and **threading**.

## 1. Clarify in one breath
- The **provider** (Gmail, Outlook, IMAP servers) owns the mail; the client is a **cache and a view** — that distinction shapes everything.
- A user's mailbox is millions of messages, changed by the provider and by other devices.
- Reads are frequent; writes (send, flag, move, delete) are user actions that must survive retries.
- "Search" and "unread count" are the two things that must be right.

## 2. Pull vs push from the provider
- **Push**: where the provider supports it (Gmail API push notifications via Pub/Sub, Outlook webhooks), subscribe per account and get a ping; then fetch the change.
- **Pull**: IMAP has IDLE for the selected folder, and a `UID` cursor otherwise. Model a sync cursor per `(account, folder)`: the highest UID/`historyId` applied.
- A sync worker per account asks "what changed since cursor X", applies the delta, advances the cursor. If the cursor is too old (provider expires them), fall back to a bounded full resync of headers — and say so.

## 3. Local storage: headers, bodies, threads
- Store **metadata for all messages** (sender, subject, date, folder, labels, read flag, snippet) and **bodies lazily** — a 100,000-message mailbox is a few tens of MB of metadata and gigabytes of bodies. That is the single most important storage decision.
- Fetch bodies on open, cache with a TTL, and prefetch the next few messages in the list.
- **Threading**: group by `Message-ID` / `In-Reply-To` / `References` headers, falling back to subject+participants normalisation when a provider strips headers. Store a `thread_id` computed at ingest; new messages join an existing thread. Late-arriving messages (replied before the parent arrived) merge threads — a cheap merge is why the thread id is derived, not user-visible.
- Lists are always "top N threads by date" per folder/label view; read from a per-view index, not by scanning all messages.

## 4. Sending without duplicates
- The client creates a **draft id (UUID)** and sends with an idempotency key = draft id. Retries reuse the key, so a timeout never results in two copies of the mail.
- Send flow: the client stores the message in an **outbox** locally → the API accepts it (idempotent) → a worker hands it to the provider → the message's state becomes sent, with the provider's message id recorded.
- If the provider accepts but the reply times out, the retry asks the provider "did you get idempotency key K?" where supported, or checks the provider's Sent folder by Message-ID (which the client generated and stored) before resending. **Generate the Message-ID client-side** — it is the one identifier you control end to end.
- Attachments: upload to object storage first, get a content id, then send a message referencing the upload. Big files are a signed URL, not a multipart stream through the API.
- Optimistic UI: the message appears in Sent as "sending"; a failure shows a clear retry, and the retried send reuses the same key.

## 5. Search
- Index headers and the first few thousand characters of bodies into a per-user search index; full-body search falls back to the provider's search where it exists.
- Index updates come off the sync stream, so search is eventually consistent with the mailbox by seconds — acceptable and worth stating.
- Per-user indexes sharded by `user_id` keep search local; a user's index is rebuilt by replaying from a cursor if corrupt.

## 6. Multi-device state
- Read/unread, flags, labels, folder moves and drafts sync through the same change stream. Use a per-field `updated_at` with last-writer-wins — the provider is the arbiter for anything it owns (e.g. its own read state), so your state converges to the provider's, not the other way round.
- Drafts are per device until synced: the provider's draft folder is the source of truth for existing drafts, and a conflict between two devices' edits of one draft is resolved by version (a draft is a small document with a version number).

## 7. Push to the user's devices
- New mail notification: the provider ping → sync worker → push to the user's device tokens and to any open websocket; the notification carries the sender, subject, snippet, and the message id, so the device can render without a fetch.
- Notifications are deduplicated by `(account_id, provider_message_id, device_token)`; a reconnect with `last_seen_event_id` gets the backlog.

## 8. Edges worth naming
- **Shared mailboxes** and delegation: extra ACL rows on `(account_id, user_id, permissions)`; the view is filtered by permission, not by copying mail.
- **Vacation/auto-delete rules** run as a rule engine on the sync stream.
- **Storage growth**: metadata is small; prune bodies after a year for inactive accounts, keep them for active ones.
- **Offline compose**: outbox retries on reconnect with the same idempotency key — offline is the default case, not an error.

## 9. What the interviewer is listening for
- "Metadata always, bodies lazily" — the decision that makes 100,000-message mailboxes workable.
- "A sync cursor per folder, and a fallback when the cursor expires."
- "Client-generated Message-ID plus an idempotency key on send is how you avoid duplicate mail."
- "Thread ids are derived at ingest and mergeable; lists read from per-view indexes."
