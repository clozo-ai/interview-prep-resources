# Design a rental marketplace (peer-to-peer homes): the system design interview breakdown

**The prompt:** "A rental marketplace lists 2 million homes. Hosts set availability on a calendar; guests request dates, pay, and the calendar must never double-book. Search is by map, dates and filters. Design it."

The interview is about **range-based availability**, **whose write wins on a calendar**, and **search that respects availability without scanning every calendar**.

## 1. Clarify in one breath
- A **listing** has a **calendar** (per date: available, blocked by host, booked, with a price).
- A **booking** covers a date range `[check_in, check_out)` and is confirmed by payment.
- Search filters by location, dates and amenities; a listing must only appear if every night in the range is free.
- A host can change prices and block dates at any time, but never over a booked night.

## 2. The calendar is one row per listing per night
- `calendar(listing_id, date, state, price, booking_id, version)` with primary key `(listing_id, date)`. Two years of calendar per listing is ~730 rows: small, local, cheap to read.
- Blocking or pricing a range is an upsert over that range: `INSERT ... ON CONFLICT DO UPDATE WHERE state <> 'booked'` - a host edit can never overwrite a booked night because the conflict clause refuses it.
- A booking writes `state='booked', booking_id` over the nights with `WHERE state='available'` in one transaction; if any night is not available, zero or fewer rows update than expected and the transaction rolls back. That single check is the no-double-book guarantee - no lock needed on the listing as a whole.

## 3. Confirm in two phases: hold, then book
- A hold writes `state='held', hold_id, expires_at` for the nights, again conditional on `state='available'`.
- Payment then confirms: `UPDATE calendar SET state='booked' WHERE listing_id=? AND date BETWEEN ? AND ? AND hold_id=? AND expires_at > now()`. If the number of updated rows does not equal the number of nights, the hold expired - refund or re-hold.
- Holds are visible to search as "not available" only if still alive; a read treats an expired hold as available and a sweeper tidies it.

## 4. Search must not scan calendars
- Maintain a per-listing summary: `blocked_ranges` as a small list of merged intervals, refreshed on every calendar write. "Is this listing free 12-18 Aug" is a check against a handful of intervals, not 7 rows.
- For a fully general date search, precompute per-listing `available_from` and `min_nights` plus the blocked intervals in a search document (inverted index / search engine); the search engine filters by location, price band, capacity and "no blocked interval overlaps the query range".
- The final list is also filtered at read time against the live calendar for the top N candidates only - search may be a few seconds stale, the booking page never is.

## 5. Pricing and fees
- Nightly price is on the calendar row, so a host's seasonal pricing is data, not a formula at read.
- The quote for a stay snapshots: sum of nightly prices + cleaning fee + platform fee + tax, each with its rule version. If the host edits a price mid-checkout, the guest keeps the quoted price because the quote is a row until it expires.

## 6. Reviews and their timing
- A review is tied to a completed booking and is written once per side; it is published when both are in or when the window closes (double-blind).
- The listing's rating is an aggregate updated on publish (count, sum) - never a `AVG` over reviews at read.

## 7. Scaling and hotspots
- Shard by `listing_id`: calendar, listing, photos are co-located; a booking is a single-shard transaction over a range of rows.
- A hot listing (viral property) is one shard and a small row set: a per-listing cache of the calendar page with a version stamp, invalidated on write, absorbs the read storm.
- Booking events feed payouts, messages and search-index updates through an outbox published after commit.

## 8. What the interviewer is listening for
- "One row per night, conditional updates, row count checked in the transaction - the calendar is the lock."
- "Holds expire by timestamp and confirmation re-checks the hold id inside the update."
- "Search uses precomputed blocked intervals, never a scan of all calendars."
- "Quotes are snapshots so host edits cannot change a checkout price."
