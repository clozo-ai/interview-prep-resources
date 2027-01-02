# Design a car insurance quote engine: the system design interview breakdown

**The prompt:** "An insurer sells car insurance direct. A quote depends on driver, vehicle, address, history and a hundred rating factors, and must come back in under two seconds. Quotes are valid for 30 days; a customer buys one, and the price they were shown must be the price they pay. Design it."

The interview is about **compute-heavy pricing that must be reproducible**, **versioned rules**, and **a price that is a contract**.

## 1. Clarify in one breath
- A **quote request** collects facts (driver age, car, postcode, claims, cover level) and returns a **quote**: a price, a set of cover options, and an expiry.
- Pricing is a **rating engine**: a decision table plus a model whose outputs are multipliers.
- When the customer buys, the quote is **bound**: the price and the rating version are frozen onto the policy.
- Changing a factor mid-day must not change a quote that was already given.

## 2. Separate collection from pricing
- The quote API validates input into a canonical `risk` object (schema-versioned), then calls the rating engine. Two steps, two failure modes: a bad postcode is a 400, a rating timeout is a retryable 503.
- Third-party facts (vehicle from registration lookup, claims history from a data bureau, address from postcode) are fetched concurrently with per-source timeouts and cached: a vehicle lookup for the same registration is the same answer for a week.
- If a bureau is down, the quote proceeds with a defaulted factor and flags `assumption=true` - it never blocks the funnel.

## 3. Pricing is a pure function of (risk, rating_version)
- `price = base_rate(cover_level, rating_version) * product(factor_i, rating_version)`, each factor coming from a decision table (`age_band`, `postcode_risk`, `vehicle_group`, `ncd_years`...).
- The rating version is a timestamped, immutable bundle of tables. A quote stores the `rating_version` it was priced with. Recomputing any historical quote is then exact - and that is what regulators and complaints teams ask for.
- Tables are loaded into memory per version; a version is published with a diff and an effective date, and the server picks the version at request time by `effective_at <= now()`. Publishing a new version is a deploy, not an edit of live rows.

## 4. The quote is a contract, so freeze it
- A quote row stores the canonical risk, the factor breakdown, the price, the version and `expires_at = now() + 30 days`.
- At bind time, a background re-rate runs against the current version. If the price moved, the difference is surfaced as a new quote, and the original is honoured if within tolerance - the rule lives in policy config, not in code.
- Binding is idempotent per `quote_id` (unique index on `policy.quote_id`), so a double-clicked "Buy" creates one policy.

## 5. Throughput and caching
- Quotes are stateless: no session, no lock. Scale horizontally; the only shared state is the version bundle in memory.
- Cache at the level of **factors**, not of whole quotes: the postcode table and vehicle group table are small and hot; the bureau lookups are cached per (source, key, ttl).
- A quote is written once to a fast store (the funnel screen reads it back for the next step). Quotes that are never bought expire; a TTL on the quote table keeps it small.

## 6. Rules changing and testing
- Every factor table carries the rating version and a changelog row: who changed the band and why. A "what-if" endpoint prices the same risk against a draft version so actuaries can compare without a deploy.
- Shadow pricing: a candidate version can run alongside production on live traffic, logging both prices without showing them, so a regression is caught before it goes live.

## 7. Fraud and abuse
- The quote endpoint is anonymous, so it is the one that gets scraped. Rate-limit per IP and per registration looked up, require a device token after N quotes, and return a shortened quote for anonymous callers.
- A quote fetched from a different device than the one binding it is flagged, not blocked.

## 8. What the interviewer is listening for
- "The quote stores the rating version, so every price is reproducible and binds to what was shown."
- "Rating tables are immutable, versioned bundles selected by effective date."
- "Pricing is a pure function of (risk, version) so it can be shadow-run and tested."
- "Bind is idempotent on quote id, and a re-rate at bind surfaces a difference rather than silently repricing."
