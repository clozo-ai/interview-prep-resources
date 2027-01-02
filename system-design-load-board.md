# Design a freight load board: the system design interview breakdown

**The prompt:** "Shippers post loads that need to move from A to B on a date. Carriers search for loads, post their truck's location and availability, and bid or book. Build the load board."

The interview is about **a matching marketplace with a live search over changing supply and demand, plus a booking step that must not double-sell a load**.

## 1. Clarify in one breath
- Actors: shipper (post a load, pick a carrier, track), carrier (search, bid, book), broker (facilitates), dispatch system (tracking, appointments).
- Objects: `load` (origin, destination, pickup window, equipment, weight, rate, status, shipper), `truck` (carrier, current location, available window, equipment), `bid` (load, carrier, amount, expires), `booking` (load, carrier, rate, confirmations).
- Targets: search results for "loads near my truck in the next 48h" under 300ms; a load is booked by exactly one carrier; bids visible in real time.

## 2. Geography is the hard part from the start
- Posts and searches are all "near" queries: loads by pickup radius, trucks by location radius, plus a date window and equipment. Use a geospatial index (PostGIS `geography` columns with GiST, or a dedicated geo index) and query by bounding box then distance.
- Partition the search by date window: the "next 72 hours" board is hot, and a query that scans older dates is wasted work. Keep active loads in a hot index; archive booked and expired ones.
- For long-haul, a "corridor" search (loads whose route passes near my truck's next empty leg) is a nice stretch: precompute a simplified route line per load and index it, or filter by distance from origin/destination points first.

## 3. Posting, editing and expiry
- A load is a state machine: `draft` -> `open` -> `booked` (or `expired`, `canceled`). Edits to an open load bump a `version` and re-index; bookings carry the version they were made against.
- Expiry is time-based: pickup window passes or a manual "no longer available". An expiry sweeper closes stale loads and removes them from the search index in batches.
- Everything is idempotent on a client-supplied key so a flaky mobile connection does not post twice.

## 4. Search freshness and ranking
- The board changes constantly; a pure batch index that refreshes every 10 minutes is stale in a fast lane. Use a search index (or the relational DB's geo index for the first version) with near-real-time updates: a write to `load` publishes a change event, and a small consumer upserts into the index within seconds.
- Rank results by distance to pickup, then rate per mile, then recency, then shipper rating. Carriers can sort and filter; the default sort should favour loads that are close to the truck and pick up soon.
- Cache the top pages for common queries for a few seconds (the "near Dallas, dry van, next 48h" query repeats a lot). Short TTL plus a version bump on any local change is enough; exact freshness is not needed for a search page.

## 5. Bidding without races
- Bids are append-only rows keyed by `(load_id, carrier_id, attempt)` with a unique "active bid per carrier" constraint. A new bid on the same load supersedes the old one.
- The shipper sees bids in real time (websocket or a short poll against an index ordered by amount). Accepting a bid is a compare-and-set on the load: `UPDATE load SET status='booked', carrier=?, version=version+1 WHERE id=? AND status='open' AND version=?`.
- The booking must write one `booking` row in the same transaction. Two simultaneous accepts on the same load resolve to one winner; the loser gets "someone else booked it" and their bid stays visible in history.
- If a bid expires (a rate is only good for 15 minutes), an expiry job marks it and the shipper UI hides it; accepting an expired bid fails cleanly.

## 6. From booking to delivery
- After booking, the load leaves the public board and goes to a shipment view: tracking pings (location updates, ELD integration), documents (rate confirmation, bill of lading, proof of delivery) in object storage with signed URLs, appointments and status changes.
- Location tracking is high-volume and per-shipment; keep pings in an append-only time-series table with a retention window, and expose only the latest ping plus a breadcrumb trail.
- Notifications on booking, pickup, delay and delivery; each carries a deeplink to the shipment.

## 7. What the interview is really checking
- Geo-radius queries with an index, partitioned by date window, plus corridor search as a stretch.
- A state machine for the load with a version, expiry sweeping and idempotent posting.
- Near-real-time index for search freshness with short-TTL caching.
- Compare-and-set booking so a load is sold once, and bidding rules with per-carrier uniqueness.
- Separation of the board from the post-booking shipment view with tracking and documents.

**Trade-offs to name:** relational geo index (simple, one datastore) vs dedicated search engine (fast filters, sync lag); geometric corridor precompute (powerful, storage) vs bounding box (cheap, misses); server-side accept lock (safe) vs optimistic versioning (cheap, retry); cached pages (fast) vs live index (fresh).

## 8. Follow-up that separates candidates
"Two carriers accept the same load within the same second, and both get a confirmation." Answer: the accept is a conditional update on version/status inside one transaction with the booking insert; the row lock serializes the two, the second update matches zero rows and gets "load already booked" while the first gets the booking; both UI streams subscribe to the load's version so both see the winner immediately.

## 9. The 60-second summary
Shippers post loads into a state machine with versions and idempotent writes; carriers search a near-real-time geo index by radius and date window, ranked by distance and rate, with short-TTL caching of hot queries; bidding uses append-only unique-active rows and booking is a compare-and-set that writes exactly one booking in the same transaction; booked loads leave the board for a shipment view with tracking pings, documents in object storage and status notifications.
