# Design podcast ad insertion and measurement: the system design interview breakdown

**The prompt:** "Design a system that serves adverts into podcast episodes: dynamically inserted into the downloaded file, targeted per listener, with reporting on impressions and downloads."

The interview is about **a long-lived download that cannot be recalled**, **number attribution with no client-side SDK**, and **serving a different file to listeners of the same show**.

## 1. Clarify in one breath
- Actors: listener, podcast app, publisher (show owner), advertiser, hosting platform (ours).
- Objects: `show`, `episode` (audio master + ad slots), `campaign` (targeting, flight, budget), `audio_creative` (a preroll/midroll), `ad_request`, `stitched_file`, `impression`.
- Targets: insert ads in seconds when the client requests; serve targeted ads without serving stale creatives; attribute impressions and completions with a defensible method.

## 2. The download is the transaction
- Podcast apps fetch the enclosure URL and expect an audio file; there is no SDK to call back. So the ad decision happens at **request time**: the server sees the user agent, IP-derived geography, and any per-show audience cookie or token embedded in the feed URL (custom prefix per audience), picks the ad slots, and stitches the creatives into the master file.
- Time-based insertion needs chapter markers: each ad slot is defined in the master with a `start_ms`, `duration` and rules (preroll, midroll, postroll). Stitching at the boundary splits the master at the nearest frame boundary and concatenates MP3 or AAC frames — no re-encode if the formats match, which is why audio creative specs are strict.
- Caching is per `(episode_version, creative_set, format)`; a single stitched file serves many listeners. If the ad decision is personalised per listener, caching still works within an audience bucket.

## 3. Targeting that can be honest about its limits
- Targeting is coarse on purpose: show, episode topic, geography from IP, daypart, and audience token (e.g. a subscriber cohort encoded in the feed URL). No device-level tracking beyond the request.
- Frequency capping is per listener only if there is a listener key (the token); otherwise cap per show per day. Say which one you chose, because the reporting numbers depend on it.

## 4. Budgets and pacing under download semantics
- Ad servers see requests, not played seconds; a single listener can re-download. Deduplicate impressions by a hash of `(request fingerprint, creative, time bucket)` and document the assumption.
- Budgets decrement per serving decision in the ad server, with a conditional update, so a campaign that hits its cap stops serving immediately; asynchronous billing reconciliation compares ours to the advertiser's reports, and discrepancies are expected without an SDK.

## 5. Reporting without a client SDK
- The available signals are download requests (whose IP and user agent are known), optional beacon URLs in show notes, and the advertiser's own promo codes or landing-page traffic. Report downloads as "delivered impressions" and be explicit that completion is estimated; do not sell "listens" that you cannot measure.
- Attribution: unique URLs per creative, promo codes, and post-purchase survey questions — the standard honest mix. If an app vendor exposes metrics, use them for calibration only.

## 6. Content changes and takedowns
- Once stitched, a file cannot be edited; therefore the ad decision pins the creative version, and a takedown or compliance removal must expire the cache entry and, where possible, serve a refreshed file on the next request. Old downloads are out of reach — say so in the design.

**Trade-offs to name:** dynamic per-request stitching (targeted, cache fragmentation) vs baked-in ads (cheap, no targeting); anonymous coarse targeting (privacy-friendly) vs app-level listener IDs (better capping, more consent); byte-exact stitching (no re-encode cost) vs loudness normalisation in the stitcher.

## 7. Follow-up that separates candidates
"An advertiser's report says 40% fewer impressions than ours." Answer: a download request is not a play — we count requests, they count opens or plays. Reconcile by serving unique URLs per creative, deduplicating re-downloads on a request fingerprint, and agreeing on the definition in the contract.

Full breakdown in the repo: `system-design-podcast-ad-insertion.md`.
