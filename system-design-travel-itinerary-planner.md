# Design a travel itinerary planner: the system design interview breakdown

**The prompt:** "A trip planner builds day-by-day itineraries for 8 million users - flights, hotels, activities, restaurants - from a user's dates, destination, budget and preferences. Users can reorder, book, and share the plan. Design it."

The interview is about **assembling a plan from heterogeneous suppliers with availability**, **optimising a route with time windows**, and **keeping the plan consistent when a booking changes**.

## 1. Clarify in one breath
- Suppliers: flights, hotels, activities (ticketed with start times), restaurants (reservation slots). Each has its own API, latency and cacheability.
- The planner reads a lot and books a little; a plan is a DAG of items ordered in time.
- Sharing is read-only view with the owner's permissions.

## 2. The itinerary is a versioned document, bookings are references
- `trip(id, owner_id, destination, start_date, end_date, budget, version)` and `trip_item(id, trip_id, day, order, type, supplier_ref, starts_at, ends_at, price_estimate, locked, booking_id)`.
- A booked item keeps a `booking_id` pointing to the confirmed reservation; price shown becomes the booked price. Unbooked items are estimates with a `refreshed_at`.
- Every edit bumps `trip.version`; sharing a trip pins the viewer to a version or follows live - choose explicitly.

## 3. Search is federated with budgets
- Each supplier adapter has a timeout and returns a normalised offer (id, times, price, location, cancellation policy). Fan out in parallel with a per-supplier latency budget; partial results are fine and show "hotels still loading".
- Cache supplier search results keyed by query and a short TTL (availability changes); cache hotel descriptions and photos much longer (they do not).
- Deduplicate offers by supplier + property id, not by fuzzy name.

## 4. Planning is a constrained route over time windows
- Each item has `starts_at` (or a window), duration, location and cost. The day plan is a small TSP-with-time-windows per day: greedy nearest-feasible first, then local swaps to reduce travel time. With <= 10 items a day this is fast enough to run on save.
- Travel time between locations comes from a distance/time matrix (cache by geohash pair at the hour's granularity); the planner's constraint is that travel + duration fits before the next fixed-time item.
- Preferences are filters and weights: budget as a hard or soft constraint (state which), pace, and interests.

## 5. Bookings are sagas
- Booking a trip is a sequence of supplier confirmations (flight, hotel, activities). Each confirmation is a step with an idempotency key; if a later step fails, the saga compensates earlier steps according to the cancellation policy.
- A confirmed booking change (e.g. flight moved) writes a change event that flags the itinerary for re-validation; it does not silently rewrite the user's day.
- Prices for booked items are immutable snapshots of the supplier's confirmation; never recompute them.

## 6. Trade-off to name
- **Fresh availability vs speed**: fetching live availability for every item on every view is too slow and rate-limited; showing cached estimates with a "check price" action is fast but can surprise. Choose cached estimates with an explicit refresh on the day the user books.

Full breakdown in the repo: `system-design-travel-itinerary-planner.md`.

**A hotel booking confirms after the flight, and the flight's price has risen by the time the user clicks book. What does the itinerary show, and where is the price snapshot taken?**
