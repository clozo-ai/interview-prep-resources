# Design an address verification and autocomplete service: the system design interview breakdown

**The prompt:** "A checkout has a postal address field. As the user types, suggest addresses; on submit, standardize and validate the address and flag ones that cannot be delivered. Build it."

The interview is about **a low-latency typeahead over a curated dataset, a deterministic standardization step, and honest handling of an external reference dataset you do not control**.

## 1. Clarify in one breath
- Actors: shopper (types and submits), checkout API, the verification service, the reference dataset owner (postal authority or vendor), the warehouse/routing system (needs deliverable addresses).
- Objects: `address input` (free text), `suggestion` (formatted address, id), `verified address` (standardized fields, deliverability verdict, geocode, confidence), `reference dataset` (postal addresses loaded from the vendor).
- Targets: suggestions under 150ms p95 after 3 characters; verify under 300ms; no blocking of checkout on a vendor outage; never claim "verified" on a guess.

## 2. The reference dataset determines the architecture
- Postal address data comes from a postal authority or a vendor (Royal Mail PAF, USPS, commercial vendors) with licensing terms: often a local data file refreshed monthly or quarterly, not a public API. Plan for a large local dataset (tens of millions of addresses) and periodic full reloads.
- Store the dataset in a read-optimized form: a keyed table or a search index built for prefix queries. Each row has a canonical formatted address, structured fields (number, street, locality, postcode), and a geocode or delivery point id.
- Because updates are batch, use a versioned dataset: build v(N+1) alongside v(N), run smoke tests, flip an alias. No in-place mutation, and quick rollback.

## 3. Autocomplete: prefix search that is fast and stable
- Query: "as the user types, suggest addresses". Index by the fields users type: street name, postcode, locality. A prefix search over street names with a postcode filter returns candidates; for house numbers, only complete them once the street is known.
- Data structure: a search index (or a trie built per build) keyed by normalized street tokens and postcode prefixes. Prefix queries over millions of rows are solved by an inverted index with edge n-grams or a compressed trie, not by `LIKE '%foo%'` on the main database.
- Normalization is the same at index and query time: lowercase, strip punctuation, collapse abbreviations ("St" = "Street", "Rd" = "Road") using a synonym table, and handle a few local conventions (postcode with or without a space).
- Low latency: serve from a read replica or an in-process index per node, cache the top results per query prefix for a minute, and debounce the client to ~150ms after keystrokes. Show "no suggestions" gracefully and always allow free-text submission.

## 4. Verification and standardization is a second, deterministic step
- On submit, do not reuse autocomplete only - verify the full address: parse free text into fields (number, street, unit, locality, postcode, country), match against the dataset, and return standardized fields plus a verdict: `verified` (matched to a delivery point), `corrected` (suggest the closest with a diff), `ambiguous` (multiple matches - let the user pick), `undeliverable` (postcode/street mismatch, missing number).
- Verification matching is mostly rules, then fuzzy: exact postcode+number+street; then postcode+street with no number; then fuzzy street within postcode. A confidence per field so the UI can say "we think you mean".
- Do not silently change an address: return the correction as a suggestion with the original kept, and let the user accept. Silent correction is how orders go to the wrong street.

## 5. Vendor outages and graceful degradation
- If the vendor exposes an API for verification, wrap it with a timeout (say 200ms), a circuit breaker and a cache keyed by normalized input. On outage, fall back to the local dataset version if one exists, or mark the address `unverified` and let checkout proceed with a flag for the fulfilment system.
- Never block checkout on the vendor. An order with an unverified address is better than a lost order; the fulfilment team follows up.
- Cache vendor responses for a day; addresses repeat across users and sessions far more than you would guess. Deduplicate concurrent identical lookups (single-flight) to avoid hammering the vendor.

## 6. Downstream use and geo
- The verified address carries structured fields and a geocode (lat/lon) or delivery point id that routing and delivery partners consume. This is the real business reason for verification: deliverability and routing.
- International: the field model differs by country (postcode formats, state/province, no house numbers in some places). Keep a country strategy that knows which fields are required and which dataset to query, and only enable strict verification for countries where the data covers it.
- Audit: keep the original input, the verdict and the dataset version on the order for disputes and analytics (verification rate, correction rate by country).

## 7. What the interview is really checking
- A local, versioned reference dataset built as a prefix-searchable index, with cheap atomic switch and rollback.
- Normalization shared by index and query time, abbreviations and synonyms.
- Autocomplete (prefix, cached, debounced) separated from deterministic verification with fuzzy fallbacks and a verdict enum.
- Never silently mutate an address; return suggestions with a diff.
- Vendor API wrapped with timeout, breaker, cache and single-flight; checkout never blocked.

**Trade-offs to name:** local dataset (fast, licensed periodic refresh) vs live vendor API (fresh, latency and dependency); trie in memory (very fast) vs search index (flexible, network hop); strict verification (clean data, can block) vs accept-with-flag (no lost orders, dirty data); aggressive correction (fewer user steps) vs suggestion-only (safe, slightly more friction).

## 8. Follow-up that separates candidates
"The vendor verification API is timing out during Black Friday and 8,000 checkouts an hour need an answer." Answer: the circuit breaker opens after a burst of timeouts and verification falls back to the local dataset build (with a note that it may lag the latest quarterly file); when the local dataset also cannot confirm, the address is accepted as `unverified` with a flag rather than blocking the order; repeated lookups hit the cache and concurrent identical ones are single-flighted; the fulfilment team reconciles unverified orders later and alerting shows the vendor's error rate.

## 9. The 60-second summary
Load the postal reference dataset into a versioned, prefix-indexed store with shared normalization; suggest addresses with a debounced, cached prefix search over street and postcode; on submit, parse and match deterministically with fuzzy fallbacks into verified/corrected/ambiguous/undeliverable verdicts, and show corrections as suggestions instead of silent edits; wrap any vendor API with timeout, breaker, cache and single-flight so checkout never blocks; store the original input, verdict and dataset version for audit and downstream routing.
