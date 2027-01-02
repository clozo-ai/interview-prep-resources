# Design an RSS feed reader: the system design interview breakdown

**The prompt:** "Design a feed reader. Users subscribe to thousands of RSS/Atom feeds, the app polls them, and shows new items fast without hammering the publishers or repeating items."

The interview is about **polite polling at scale**, **deduplicating items across feeds**, and **fan-out to many subscribers without re-parsing**.

## 1. Clarify in one breath
- Actors: reader, publisher (arbitrary third-party server), the crawler.
- Objects: `feed` (url, etag, last_modified), `subscription` (user, feed), `item` (feed_id, guid, published_at, content), `read_state`.
- Targets: new items visible within minutes, each feed fetched at most every N minutes (adaptive), no item shown twice, a dead feed backs off instead of retrying forever.

## 2. Fetch once per feed, fan out per subscriber
- The unit of work is the **feed**, not the user. A feed fetched once is parsed once, items are stored once, and fan-out is just "which users subscribed to this feed id" — the classic publish/fan-out split. With millions of users sharing popular feeds this is the only thing that makes polling affordable.
- A scheduler holds `feed_id -> next_poll_at` and a `poll_interval` that adapts: `etag`/`Last-Modified` conditional requests return 304 cheaply; feeds that change often poll every 10 minutes, quiet ones hourly, dead ones exponential backoff capped at 24h. `Retry-After` and HTTP 429 are respected and set the next poll.
- Poll workers claim due feeds with `FOR UPDATE SKIP LOCKED`, fetch with a short timeout, and survive per-host rate limits by a token bucket keyed by host so we never exceed polite concurrency against one publisher.

## 3. Item identity and dedupe
- An item's identity is its `guid` (Atom `id`, RSS `guid`), falling back to a hash of `(link + published_at)` when the feed has none. Unique constraint on `(feed_id, guid)` makes repeated polls idempotent.
- Feeds often mutate items (fix a typo, change content). If the `updated` timestamp or content hash changed, store a new version; the reader shows the latest but keeps the previous for diffing.
- Cross-feed duplicates ("same article reprinted on three feeds with different guids") are handled at ranking/display time by canonical link, not at storage time.

## 4. Fan-out and unread state
- New item events go on a queue; a fan-out worker writes the item into each subscriber's timeline (push for most users, pull for accounts subscribed to >1000 feeds where merging on read is cheaper). The rule: push below a subscription threshold, pull above it.
- Unread state is `(user_id, item_id, read_at)`; marking a whole feed read is a single row `(user_id, feed_id, read_up_to)` that shadows per-item rows, so "mark all read" stays O(1) instead of touching a thousand rows.

## 5. Serving the reader
- The timeline is a per-user list sorted by `published_at` (and ranked by interest if you want it), served with keyset pagination (cursor = last item id and timestamp), never OFFSET.
- Full-text search over stored content is a search index fed by change events. Browser apps poll a delta endpoint or use a websocket for "new items available" count.

## 6. Failure and friendliness
- Dead feeds: 404/410 deactivates the feed, 5xx backs off, and the UI shows the last error to the user rather than silently stopping.
- The crawler sends a clear User-Agent with contact, one connection per host, respects `robots.txt` for the feed url, and limits body size to avoid malicious feeds.

**Trade-offs to name:** shared polling (cheap, feeds must be public URLs) vs per-user polling (isolated but wasteful); push fan-out (fast reads, heavy writes) vs pull merge (cheap writes, slow heavy readers); storing content (searchable, but copyright and storage) vs storing summaries.

## 7. Follow-up that separates candidates
"A feed with 2 million subscribers publishes 50 items in one minute." Answer: one parse, 50 item rows, one fan-out message per item (or a batch per feed), workers chunk subscriber lists into batches of 1000; push users have the items in a minute, pull users see them on next read, and a circuit breaker stops the fan-out if the queue backs up so old readers never see hours-late "new" items.

Full breakdown in the repo: `system-design-rss-reader.md`.
