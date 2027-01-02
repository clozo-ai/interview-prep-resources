# Design a property listings site: the system design interview breakdown

**The prompt:** "Design a site like a real-estate portal: agents list properties for sale or rent, buyers search by area, price and bedrooms, and listings expire or get sold."

The interview is about **search over a changing, location-heavy catalogue**, **listings that have a life cycle**, and **freshness: a sold home must stop showing up as available**.

## 1. Clarify in one breath
- Actors: agent (creates and edits listings), buyer (searches, saves, contacts), moderation (approves listings), indexer.
- Objects: `listing`, `listing_media`, `agent`, `inquiry`, `saved_search`.
- Targets: search p95 under 200ms, a status change visible in search within seconds, no duplicate listing from a double-submitted form.

## 2. Listing as a state machine
- `draft -> pending_review -> active -> (under_offer | sold | rented | withdrawn | expired)`.
- Every transition is a conditional update on `(id, version)`, writing an outbox event in the same transaction; a relay publishes the event to the search pipeline.
- Expiry is a scheduled job that transitions `active -> expired` after `expires_at`, and the agent gets a reminder before it lapses.
- A listing's public URL is stable across states; a sold page shows "Sold" instead of 404 so links and SEO value survive.

## 3. Search index and freshness
- The primary store is relational; the search index is a derived view with the fields buyers filter and sort on: geo point, price, beds, baths, area, property type, status, listed_at, and a denormalised thumbnail.
- Indexing is event-driven: outbox -> queue -> indexer writes the document with the listing's version, and an older version never overwrites a newer one (the indexer checks the version).
- Nightly reconciliation scans for listings whose index version differs from the database and re-indexes them; this is the safety net when the queue drops a message.

## 4. Geo search done properly
- "Within 5 km of this point" is a geo-distance filter in the search engine; "this map viewport" is a bounding-box filter that is cheaper and is what the map uses while the user drags.
- Map viewports return clustered counts first, then individual pins when zoomed in, so dragging never pulls thousands of documents.
- Saved searches store the query and a cursor of the newest seen listing id; a fan-out job checks new listings against saved searches rather than querying all saved searches on every write.

## 5. Media
- Photos are uploaded straight to object storage with presigned URLs; the listing only stores the keys and the ordering.
- A transcoding worker creates the size variants (card, gallery, full) and a blurhash placeholder so the search card renders instantly; the listing is not marked complete until its first photo has variants.
- Deleting a photo marks it removed and the CDN purge is best-effort; storage lifecycle cleaning happens in a background job.

## 6. Inquiries and anti-abuse
- A contact form creates an `inquiry` row tied to `(listing_id, buyer_id, agent_id)` and is rate-limited per buyer and per listing to stop spam bursts.
- Duplicate submissions are deduplicated on an idempotency key derived from the form session.
- A listing can be flagged by users; flagged listings go to a moderation queue and three distinct reports in an hour auto-hide a listing until reviewed — a policy to state, not a hard rule.

## 7. Trade-offs to name
- **Relational-first vs search-engine-first:** relational is the source of truth and easy to audit; the index is fast and eventually consistent. Never let the index be the only store.
- **Sync indexing vs outbox + queue:** sync keeps search fresh but couples write latency to the index; outbox + queue decouples and needs the version check.
- **Exact distance vs map bounds:** exact distance answers the question but is expensive on every drag; viewport bounds plus clustering is what real maps feel like.

**The one line to land:** listings are a state machine in the database whose every transition flows through an outbox to a versioned search index, so a sold home disappears from search in seconds and the map stays fast.
