# Design flight search: the system design interview breakdown

**The prompt:** "Users search flights from Delhi to San Francisco on a date, and you show a ranked list of options from hundreds of airlines with prices. Design it."

The interview is about **reading a huge, externally-owned inventory cheaply**, **prices that go stale before anyone clicks**, and **a redirect to booking that is not yours to complete**.

## 1. Clarify in one breath
- We **search and compare**; the airline or OTA completes the booking. We hold no inventory.
- Input: origin, destination, departure date (maybe a range), passengers, cabin. Output: itineraries, each with segments, price, and a deep link.
- Two data sources: **GDS/airline APIs** (expensive, rate-limited, per-query fees) and **our own cache of fares** refreshed in the background.
- Success metric is not "show flights" — it's **click-through to a bookable fare that still costs what we showed**.

## 2. The shape: search is a fan-out, not a database query
- `search-api` → `search-orchestrator` → a set of **supplier adapters** (one per GDS/airline), each with its own timeout, quota and circuit breaker.
- The orchestrator **fans out in parallel**, waits on a deadline (say 2.5 s), and returns whatever answered. A slow supplier must not hold the page hostage — degrade, don't wait.
- **Aggregator cache in front of suppliers.** Key on `(origin, destination, date, cabin, passengers-bucket)`. Most traffic is head queries (DEL→SFO next Friday); a 5-15 minute TTL on cached results absorbs the long tail and cuts supplier spend tenfold.
- Long tail (rare city pairs, far dates) misses cache and goes live to suppliers, with a tighter timeout and maybe fewer suppliers.

## 3. Data model — keep itineraries, not "flights"
- An **itinerary** is one or more **segments** (legs) with an **offer** (price, fare basis, expiry, supplier, deep link token).
- Store segments canonically: `(carrier, flight_number, origin, dest, dep_utc, arr_utc, cabin, seats_available_bucket)`.
- **Never cache the price without its expiry.** Suppliers return `lastTicketingDate` / fare TTL; carry it as `offer_expires_at`. Anything past that is not shown, or shown as "price may have changed".
- The deep link carries a **signed offer token** so the booking redirect refers to the exact fare we showed, not "a search like that one".

## 4. Ranking — the part interviewers poke at
- Baseline score: **total price + duration penalty + stops penalty + layover risk**, then business rules (prefer the marketing carrier, prefer same-alliance connections, penalise self-transfer).
- **Price is per passenger, per cabin, with taxes and fees**; keep the components so a filter never hides the real total.
- Rank per request, not per supplier: merge all offers, dedupe identical itineraries from different suppliers (keep the cheapest), then sort.
- Personalisation is small and explicit (loyalty programme, preferred times) — say it must not reorder so violently that the cheapest option vanishes.

## 5. Freshness and the price-change problem
- **Quote-then-book gap** is where trust is lost. Two mitigations: (a) short offer TTL and a visible "price at 14:32" stamp; (b) on click, **re-validate the offer** with the supplier before landing the user on the checkout, and show a diff if it moved.
- **Background refresh**: a crawler warms the cache for the top N routes × next 30 days on a schedule, so the 8am Monday rush finds warm cache.
- Seats are **buckets** ("9+", "3", "1") not exact — suppliers often return availability classes, not seat counts.

## 6. Budgets, failures, and the edges
- **Supplier quotas**: central token-bucket per supplier; the orchestrator checks the budget before fanning out, and falls back to cache-only for low-priority traffic.
- **Circuit breaker per supplier** with half-open probing; a dead GDS should reduce results, not fail the page.
- **Time zones**: all times UTC internally, origin/destination local time at render; a red-eye crossing the date line breaks naive date logic.
- **Multi-city and open-jaw** are just multiple search legs — but availability must be chained, which is where "does the whole itinerary price" gets hard.
- **Currency**: convert at a request-time rate, display the currency the user asked for, and store the fare in the supplier's currency.

## 7. What separates a strong answer
Fan-out with per-supplier deadlines and circuit breakers, a query-shaped cache that stores offers *with expiry*, itineraries modelled as segments plus a signed offer token so the click refers to the exact fare, ranking that merges and dedupes across suppliers rather than ordering within one, and an honest, visible answer to the quote-then-book price-change problem.
