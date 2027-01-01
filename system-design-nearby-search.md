# Design nearby search (Google Maps / Yelp style): a system design interview breakdown

"Find coffee shops within 2 km that are open now" is the question behind ride-hailing, delivery, store locators and maps. The interviewer is testing whether you know that geography is a two-dimensional index problem and that "nearby" is a read that has to be cheap at millions of queries per second.

## Requirements

- Store places (shops, restaurants, stops) with a location, category and opening hours.
- Given a point, a radius and optional filters, return matching places ordered by distance.
- Support updates: a place moves, closes permanently, or a new one opens.
- Read heavy: reads outnumber writes by orders of magnitude.

## Step 1 - the grid is not the answer

Scanning all places is O(N). You need a spatial index. Three to name, and when each wins:

- **Geohash** (or S2/H3 cells): encode lat/lng into a string; a query computes the cells that cover the circle and looks up places by cell prefix. Simple to shard, easy to reason about, cell boundaries mean you query neighbours too.
- **Quadtree**: recursively split a square into four while it holds more than K points. Good for uneven density (cities vs deserts): dense areas get deep cells.
- **R-tree / k-d tree**: bounding-box tree used by PostGIS and most databases. Fine for medium scale and offline data; harder to keep consistent under heavy concurrent updates.

The interview answer: **geohash or H3 cells in a sharded key-value store for the primary lookup, with a k-d/R-tree available for exact ranking inside the candidate set.** Say why: cell-based indexing is trivial to shard by cell id and lets you fan a query out to a handful of cells.

## Step 2 - two paths: index and rank

- **Candidate retrieval**: compute the covering cells for the radius, fetch place ids from each cell (from cache first), union them, dedupe.
- **Ranking**: exact distance with haversine, then filter by category/open-now and sort. The candidate set is small (hundreds), so this fits in one request.
- **Expansion**: if the first ring returns too few, expand to the neighbouring ring; if too many, use a smaller cell. State the limit you cap at.

## Step 3 - storage

A key-value store like Redis or a sharded KV (DynamoDB/Cassandra) keyed by `cell_id` -> list of (place_id, lat, lng, category). Place details live separately in a document store or Postgres, fetched only for the final page. Two reasons to split them: cell rows are hot and tiny; place details are cold and big.

Updates: a write moves a place by deleting its id from the old cell and adding it to the new one. This is where most bugs live - decide whether to keep the secondary index consistent inline or by a background job and name the trade-off.

## Step 4 - caching

- Per-cell cache with short TTL for the id lists, invalidated on write or by version.
- Hot cells (downtown at lunch) dominate traffic: cache the rendered result for `(rounded lat/lng, radius, filter)` for a few seconds. Rounding the query point to ~50 m makes "same query" collide profitably.
- Say the risk: opening-hours filters change hourly, so keep `open now` as a filter on place details, not baked into the cell list.

## Step 5 - the moving-object variant

If the interviewer turns it into "drivers move every few seconds" (Uber Eats couriers, taxis), the index now has hot updates:

- Update the geo index at a throttled rate (every 4-10 s), not on every GPS ping.
- Use a geofence / cell-to-delivery-zone map so a courier's cell change is the only update that reaches the index.
- Prefer a geospatial cache that supports TTL per entry (Redis GEO with `GEOSEARCH`) over rebuilding rows.

## Numbers to volunteer

- 100M places, ~10k places per 1 km cell in dense cities, query fan-out over 5-15 cells.
- p99 target under 100 ms end to end; index lookups are single-digit ms from cache.
- Read:write ratio ~1000:1 for a map product - design for the read path first.

## Follow-ups you will get

- **Ties and ranking beyond distance:** rating, open-now, price. Explain that ranking lives outside the spatial index.
- **Boundary cases:** a place just across a cell border must still be found - always cover the radius plus one ring.
- **Earth curvature:** haversine at city scale is enough; spherical cells (S2/H3) matter when you cross tiles.
- **Consistency:** showing a shop that closed yesterday for a few minutes is acceptable; showing a shop that was never there is not. Say that out loud.

## The 30-second version

Geohash or H3 cells sharded in a KV store hold id lists; a query covers the radius with a small ring of cells, then ranks the candidate set by exact haversine and filters on details. Cache per cell and per rounded query, throttle moving-object updates, and keep ranking out of the index.

---

*More worked guides in the [README](README.md), including [ride-hailing](system-design-ride-hailing.md), [search autocomplete](system-design-search-autocomplete.md) and [a news feed](system-design-news-feed.md). Free question library: https://interview.clozo.ai/q/ (utm_source=github&utm_campaign=repo-guides).*
