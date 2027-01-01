# Design an ad serving system: the system design interview breakdown

**The prompt:** "Design the system that picks which ad to show a user when a page loads, given a budget per advertiser."

The trap is spending the whole answer on targeting. The interviewer wants the **latency budget** (a 50–100ms auction inside a page load), the **budget control** (no advertiser overspends), and **how click/impression events come back and change future decisions**.

## 1. Clarify in one breath
- Ads shown on a high-traffic page; each request needs a response in under ~100ms including the auction.
- Advertisers set a budget and a bid; the rule is "do not exceed budget", small overspend tolerated and reconciled.
- Estimates can be approximate: we optimise expected revenue (eCPM), not exactness.
- Click and impression events arrive from the client later, and for hours afterwards.

## 2. Request path and latency budget
1. **Ad request** arrives at the edge with a session id and whatever the page can send (placement, context).
2. **Candidate retrieval** from an inverted index: match by targeting (geo, device, topic, keyword). Thousands down to a few hundred candidates.
3. **Feature lookup** from a low-latency store (in-memory, per-user profile, per-campaign stats) — the biggest latency risk, so it is a single batched call with a hard timeout.
4. **Scoring** in parallel: `bid × pCTR × pCVR`; pCTR comes from a lightweight model on the candidate features. Hundreds of candidates scored in a few ms.
5. **Auction**: second-price or VCG variant, pick the winner, filter by frequency cap and campaign pacing. Return the creative reference. Everything else fails soft: an empty response is an unmonetised impression, not an error.

## 3. Budget and pacing
- Counters must live at the serving edge: the impression is being served right now, so you cannot wait for a database round trip.
- **Reserve then settle**: the auction pessimistically increments a per-campaign counter in an in-memory store (a sharded counter or Redis), serving stops at 100% of budget. That means a small overspend on race; acceptable and reconciled later.
- **Pacing**: a campaign with a daily budget should spread spend over the day. Compare spend rate to expected traffic curve; throttle candidacy when ahead of curve. Without pacing, one campaign burns the whole budget by 10am and the auction's competition collapses.
- **Frequency cap**: per-user, per-campaign counter in the profile store; approximate (approximate counts are fine) and TTL to the campaign window.

## 4. Event pipeline
- Client sends **impression and click beacons** to a collector (a tiny pixel or fetch, non-blocking). The collector writes to a queue (Kafka), a stream job deduplicates by event id, and updates the counters and pCTR training data.
- **Attribution**: a click needs to be joined with its impression (click through the click URL with the impression id). Clicks are the expensive, sparse signal — they train the model; impressions train the CTR model.
- **Feedback into serving**: aggregation goes to the feature store every few minutes. Delayed events are expected; the auction doesn't need yesterday's click right now.

## 5. What they push on
- **"An advertiser is about to spend past budget."** The counter is at the edge with reservations; the auction checks it before returning the ad. Overspend is bounded by in-flight concurrency (a handful of requests) per campaign, accepted.
- **"A campaign goes viral."** Pacing throttles; a kill switch flips the campaign off from the serving config store, propagated by cache with a short TTL.
- **"Fraud clicks."** Dedup by event id, filter bots by simple signals (too-fast clicks, repeated IP) in the stream, and bill the advertiser on filtered counts. Say that billing is on events the advertiser can audit.
- **"The model is stale."** pCTR from a per-hour refresh, with a fallback to an aggregate rate for fresh campaigns (cold start). Never block serving on training.

## The 30-second close
Candidate retrieval from an inverted index, batched feature fetch with a hard timeout, parallel scoring of `bid × pCTR`, an auction that respects edge-resident budget counters and pacing, and an event pipeline that deduplicates, trains and feeds back within minutes — with every dependency allowed to fail soft.

## What interviewers mark you down for
- Modelling targeting detail instead of the latency budget and budget enforcement.
- Counting money in the database after serving. The counter has to be where the decision is.
- No pacing story, or a colder answer for cold-start campaigns than "fall back to the aggregate rate".
- Ignoring the event path entirely; the clicks you bill on are the whole business.
