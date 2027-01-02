# Design search autocomplete (typeahead): the system design interview breakdown

**The prompt:** "Design the suggestions that appear as a user types in a search box: popular queries, completions, and a few results — in under 100 milliseconds, for every keystroke."

The interview is about **latency at every keystroke**, **a prefix index that changes with trends**, and **knowing when not to show a suggestion at all**.

## 1. Clarify in one breath
- Input: a prefix of 1 to N characters plus optional locale and context (category, city).
- Output: top K suggestions ranked by popularity and personalisation, plus optional direct results.
- Targets: p99 under 100ms end to end, no suggestion that has never been searched, cheap to update as queries trend.

## 2. The classic answer: a trie, sharded
- A trie over query strings where each node stores the top K completions for the prefix it represents; a lookup walks the prefix and returns the node's stored list instead of searching its subtree.
- Sharding: the trie is partitioned by the first one or two characters so each suggestion request hits exactly one shard; a small prefix map routes to shards.
- Size control: only queries with a minimum count in the last window enter the trie, so the structure stays bounded.

## 3. Ranking suggestions
- Score = recent frequency × recency decay × a personal boost (what this user searched before) − a penalty for results already clicked a lot this session.
- Recent frequency comes from a rolling window (hourly buckets for the last 7 days) so a trending query climbs within minutes, not days; older history contributes a smaller smoothed term.
- Diversity: never return three suggestions that are the same query with different capitalisation; dedupe after normalisation and keep the highest-scoring form.

## 4. Keeping it fresh
- Build the trie offline from aggregated query logs (a batch job every few minutes for trending plus hourly for the long tail), publish an immutable snapshot, and swap a pointer atomically.
- A small "trending delta" layer is merged at query time: the top N trending completions per prefix are held in a tiny fast store and considered alongside the base trie.
- A/B and rollback: snapshots are versioned, so the suggestion service can serve an older snapshot if a new one looks wrong.

## 5. Protecting the latency budget
- Client-side: debounce 100ms, cancel the in-flight request on a new keystroke, and skip requests for whitespace-only or very long prefixes.
- Server-side: cache the top prefixes (say the 10,000 most common 2-3 character prefixes) in memory at each service instance; most keystrokes never touch the trie shard.
- Edge: the suggestions endpoint is cached at the CDN for anonymous users for a few seconds per prefix; personalisation only applies after a cheap base response.

## 6. Personalisation and safety
- Personalisation is a re-rank over the base list, not a second index: filter out anything the user has already visited, boost their city/language.
- Abuse: filter queries with profanity or trademark spam from the aggregation job, and rate-limit weird prefixes per IP so a bot cannot probe the entire query set.
- Don't suggest on typos blindly; if the prefix has no completions, fall back to spell-corrected prefix once before returning empty.

## 7. Trade-offs to name
- **Trie in memory vs search engine completion:** a trie is predictable and tiny; the search engine's completion suggester is less code and couples suggestions to index availability.
- **Precomputed top-K per node vs live ranking:** precomputed is fast but stale between snapshots; live ranking is fresh but costs a subtree scan on every keystroke.
- **Heavy personalisation vs global suggestions:** personalisation helps returning users; global suggestions are simpler, cacheable and fair to new users.

**The one line to land:** autocomplete is a sharded prefix trie storing top-K completions per node, rebuilt from rolling query counts and merged with a small trending delta, so every keystroke is a single fast lookup.
