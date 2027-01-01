# Design a recommendation feed: the system design interview breakdown

**The prompt:** "Design the home feed for an app that recommends posts you might like."

The trap is jumping to "collaborative filtering". The interviewer wants the **pipeline**: candidates, ranking, freshness, and what happens when the model is slow or wrong.

## 1. Clarify in one breath
- Read-heavy: 100M daily users, 20 feed loads a day, a feed page is 20 items.
- A post should appear in a follower's feed within **seconds** of publishing; a popular post can serve millions of impressions.
- Quality matters more than absolute ordering: a slightly stale but good ranking beats a fresh but broken one.
- Every impression and click must be logged, because the logs are the training data.

## 2. The three-stage pipeline
1. **Candidates (cheap, 1000s → 500).** Fan-out on write for normal users (push post id into followers' inbox lists), fan-out on read for celebrities (pull their recent posts at request time and merge). Hybrid thresholds: above N followers → pull.
2. **Ranking (expensive, 500 → 20).** A model scores each candidate with features: author affinity, recency, topic, engagement velocity, and the user's recent history. Features come from a **feature store**, computed offline for batch and online for the last few minutes.
3. **Re-ranking rules (deterministic).** Dedup, remove blocked/muted authors, diversity (at most 2 posts per author per page), ad slots, and a **freshness boost** so new posts get a chance to be seen.

## 3. Serving it fast
- Precompute the top-K feed per active user every few minutes and cache it in Redis; on request, merge the cached page with a small "latest" pull. This keeps p99 under ~200ms and survives a ranking-model outage: if the model times out (say a 50ms budget), fall back to the last cached list, never to an error page.
- Store the per-user feed in a compact list of post ids (not full post bodies). Post content lives in a separate cache/CDN by id.
- **Cursor pagination** based on a snapshot of the ranked list: "page 2" revisits the same list, so the user does not see duplicates as new posts arrive.

## 4. The parts people forget
- **Impressions vs. truth:** a post with 1M impressions and 500 likes is a bad ranking, not a good post. Track position bias; a click at position 1 is not worth the same as a click at position 15.
- **Cold start:** a new user gets a popularity + topic prior for the first sessions, then the model takes over. A new post gets a small exploratory slice of traffic.
- **Feedback loop:** the ranker can only learn from what it showed. Reserve 5% of traffic for exploration so posts don't starve.
- **Delete / edit:** removals need to propagate to cached feeds (tombstones checked at hydration time).

## 5. Follow-ups you should expect
- *"How do you fan out to someone with 50M followers?"* Don't. Pull their posts at read time and merge; store a per-author recent list.
- *"How do you keep the feed fresh while keeping ranking quality?"* A two-list merge: ranked cache + newest N, with a recency feature in the ranker.
- *"How is the model updated?"* Retrained offline daily on logged impressions; online features refreshed in minutes; shadow-scored before launch.
- *"What if a celebrity posts and 50M people open the app at once?"* Content is in CDN by id, per-user cached lists are independent, and the pull path for the celebrity is itself cached per author — the celebrity's post is one cached object, not 50M writes.
- *"Real-time feedback?"* A stream of clicks updates the session's short-term interest vector, which only re-orders the next page.

The answer that lands: push for the many, pull for the few, rank from a feature store with a hard timeout, re-rank with deterministic rules, precompute per-user lists, and log every impression because that is tomorrow's training set.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=recommendation-feed)*
