# Design multi-touch ad attribution: the system design interview breakdown

**The prompt:** "Design a system that credits the right ad touchpoints for a conversion: impressions, clicks, views, across web and app, with a seven-day click and one-day view window."

The interview is about **joining two firehoses (touches and conversions) with different identities**, **late-arriving data**, and **making the numbers reproducible and explainable**.

## 1. Clarify in one breath
- Actors: advertisers, ad servers (ours and third parties), the site or app that fires events, the analytics pipeline, the finance team.
- Objects: `touch` (impression, click, viewable impression), `conversion`, `user_key` (cookie, device id, hashed email), `attribution_window`, `attribution_result`.
- Targets: conversions credited within minutes for reporting, exactly once per conversion; the same conversion explained later from raw data gives the same answer.

## 2. Identity is the hard part
- A touch may carry a cookie id, a device advertising id (IDFA/AAID), a click id in the URL, or a hashed email. Build a `user_key` graph: edges are observed links (same click id hitting the site with a cookie, login event tying cookie to hashed email). Choose the strongest available key at conversion time, and expand the graph for the match.
- Do not merge keys aggressively: probabilistic merges create ghosts. Merge deterministically and keep the edge's provenance and timestamp so a match can be audited.

## 3. Matching touches to conversions
- On a conversion, find candidate touches for the user key: clicks in the click window, viewable impressions in the view window. The attribution model (last click, position based, linear) is a rule, effective-dated, and the chosen model version is stored with each attribution result.
- Data arrives late: a click log can lag the conversion. So attribution is a **windowed recompute**: a conversion is provisional until the largest window closes (e.g. 7 days), then it is finalised. A ledger of provisional records and final records keyed by `(conversion_id, model_version)`.
- Exactly-once: conversions are deduped by an event id from the SDK; the matching job is idempotent on `(conversion_id, touch_id, model_version)`.

## 4. Volume and the pipeline
- Impressions are the firehose; store them in a columnar warehouse partitioned by day and advertiser, with bloom filters or bitmap indexes on user keys per day so window lookups are cheap.
- Clicks are smaller and must be queryable in real time for the dashboard; keep them in a low-latency store keyed by user key and time, with a TTL equal to the window.
- Stream conversions through a queue, enrich with the identity graph, do the lookup, and write attribution results; a nightly job reconciling against the raw logs catches bugs.

## 5. Fraud and viewability
- Only count viewable impressions (a pixel in view for a second, per industry standard), and filter obvious bots by device and traffic heuristics. Keep the filter version so old numbers can be re-explained when the filter changes.
- Click spam and click injection: cross-check click-to-install time and device signals; flag suspicious touches as `excluded` rather than deleting them.

## 6. Reporting and explanations
- The report is a projection of attribution results; drill-down to the raw touches and the model rule. Discrepancies between our numbers and an ad platform's are common — say what each counts and when the windows finalise.

**Trade-offs to name:** recompute when the window closes (correct, delayed) vs credit immediately (fast, sometimes wrong); deterministic identity joins (precise) vs probabilistic (coverage, messy); storing impressions per-advertiser (isolation, duplication) vs one shared table (cheaper, noisy neighbour risk).

## 7. Follow-up that separates candidates
"Last week's numbers dropped after the nightly job ran, and the client is angry." Answer: the conversions were provisional until the 7-day click window closed; late clicks found matches and moved credit. The fix is to label provisional vs final in the API and let the client pull the finalised report for settled dates.

Full breakdown in the repo: `system-design-ad-attribution.md`.
