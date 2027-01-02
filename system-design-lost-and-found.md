# Design a lost-and-found matching system: the system design interview breakdown

**The prompt:** "Design a lost-and-found for a transport network: passengers report lost items, staff log found items at stations, and the system matches them."

The interview is about **matching descriptions that barely agree**, **custody of physical objects**, and **privacy of what people lost**.

## 1. Clarify in one breath
- Actors: owner (passenger), finder (station staff, cleaner, another passenger), lost-property office, courier for returns.
- Objects: `found_item` (category, attributes, photos, find location `station/zone/date`, storage location, custody record), `lost_report` (owner description, contact, proof of ownership), `match` (score, confirmation), `return` (courier, handover signature).
- Targets: a found item is not matched to two owners; a passenger is told quickly whether a plausible match exists; a matched item can be released only with proof and a custody trail.

## 2. Matching is recall first, precision second
- Matching fields are fuzzy and uneven: "black backpack, laptop and a blue notebook" vs "Black rucksack with electronics". The system proposes candidates; a human confirms. Never auto-return.
- Score by weighted attributes: category (exact, from a taxonomy), colour family (map navy=blue), date window (±2 days), find zone, free-text similarity, and any unique identifiers (serial numbers, tags, luggage tags) as a hard boost. Where a unique identifier matches, the recall is high enough to surface at once.
- Feedback loop: confirmed and rejected matches train the thresholds per category — a black umbrella is common, a cello is unique, and the thresholds should not be the same.

## 3. The station side is the bottleneck
- Staff log items from a phone in a noisy station: fewer mandatory fields, a photo-first flow, and a category picker. Auto-suggest category and colours from the photo, but let staff correct it. Each logged item gets a storage location (station, room, shelf) and is not searchable by the public until the logging is complete.
- Items move (to the central office after N days); the custody record is the chain: who had it, when, where. That is what a release rests on.

## 4. Owners' claims and privacy
- A lost report includes a contact and a private description; public search only shows a coarse version ("black backpack found at Central, 12 Jan") — the detailed attributes are used for matching, not published, so a pretender has to describe the item to claim it.
- Proof of ownership for high-value items (serial number, a photo, the lock screen wallpaper) is a required field for release. The claim is a state machine: `reported -> matched -> verified -> released`, and expiry (30 days) returns the item or sends it to charity.

## 5. Notifications and query latency
- Matching new found items against existing lost reports, and new reports against found items, is a queue job on both sides plus a synchronous search when the owner wants results now. Use a search index with category filters, geo/time ranges, and text similarity, not a full table scan.
- Rate-limit owners to avoid a "notify me for any black bag" flood; a subscription digest per lost report is better than a push per candidate.

**Trade-offs to name:** auto-match and auto-return (fast, wrong) vs human confirmation (slow, accurate); public vs private descriptions (searchability vs privacy); station-level find vs central consolidation (quick retrieval vs simpler storage and matching).

## 7. Follow-up that separates candidates
"Two passengers report the same black laptop bag and both produce a photo of a similar laptop." Answer: the item has one state and one lock: verify owns the claim with a unique identifier or a distinctive content detail, and the match record stores that verification; the second claimant does not see the same item marked available.

Full breakdown in the repo: `system-design-lost-and-found.md`.
