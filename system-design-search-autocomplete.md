# Design a search autocomplete: a system design interview breakdown

Autocomplete ("typeahead") looks like a small problem until you put numbers on it. The interviewer is testing whether you can keep a query fast while the underlying data changes constantly. Say the numbers out loud early, and keep the two paths separate: the read path that has to answer in tens of milliseconds, and the write path that can be minutes behind.

## 1. Clarify the requirements

- **Scale**: 10M daily users, 5 keystrokes per search, 4 suggestions per keystroke -> a few thousand queries per second at peak, with a 50x burst around big events.
- **Latency**: under 50 ms p99 for the suggestion response. This is the number that drives every other decision.
- **Data**: queries with their frequency over a recent window (say the last hour and last day), plus optional personalisation from what this user has searched before.
- **Freshness**: a trending query should appear within minutes, not hours.
- **Quality**: no offensive or spam queries, and dedupe near-identical phrases.

## 2. API and response shape

```
GET /suggest?q=sys&limit=10
-> 200 { "suggestions": [ {"text": "system design interview", "score": 0.92}, ... ] }
```

Note two things in the contract: a `limit`, and a score you can sort by. Personalisation, if it exists, is a separate ranked list merged at the end - do not make the base index depend on it.

## 3. Where the data comes from

Raw queries come from a log stream (search events + the ones that were actually clicked, which is the signal that matters). A batch job folds them into counts per prefix:

1. Normalise each query (lowercase, trim, collapse spaces).
2. For a query like `system design`, increment counts for `s`, `sy`, `sys`, ... up to a prefix cap (say 20 characters).
3. Keep the top N (say 50) queries per prefix by count.

This is the naive approach and it is fine to start with: the number of prefixes is bounded by the number of distinct queries times the cap, and you prune to top-N per prefix at every rebuild.

## 4. The trie (or its frontier)

A trie with a top-N list at every node answers a query by walking `q` characters and returning the node's list. That is O(len(q)) memory reads - fast, and easy to explain.

Two refinements worth mentioning:

- **Serve from the top of the trie only**: most queries are 1-3 characters deep, so only the shallow nodes need to be hot. Cache those in memory, keep deep nodes on disk.
- **Sharded index**: split by the first character(s) so you can update a shard without rebuilding the whole structure. Uneven letters (`s`, `c`, `p`) get consistent hashing by first two characters instead.

The write path rebuilds the trie offline (hourly and daily) and swaps it in; the online path only reads it and merges in a small "trending" list per shard refreshed every minute or two.

## 5. Caching and the hot path

- Cache the final suggestion list per query string in an LRU cache in front of the trie (a surprising share of prefixes repeat).
- Cache per-shard "answers" for the top 10k prefixes.
- A separate, strongly consistent store only for the trending list - small enough to replicate everywhere.

## 6. Personalisation without slowing it down

Fetch the user's recent queries and the base suggestions in parallel, then re-rank: any base suggestion that matches a user's history gets a small boost; drop results that fail a safety filter. This adds maybe 1 extra millisecond of merging and no extra round trip.

## 7. Failure modes the interviewer will ask about

- **Shard down**: serve from the previous index snapshot (stale by an hour is better than no suggestions), or fall back to the top global queries.
- **Index rebuild fails**: keep serving the old snapshot; alert and retry. A rebuild is not allowed to take the read path down.
- **Log stream backlog**: trending lags, base suggestions don't. Monitor the lag.
- **Ranking manipulation (spam)**: require a minimum number of distinct users behind a query, not just a high count.

## 8. What to say about trade-offs

The interview answer that lands is not the trie - it's that you separated the millisecond read path from the minute-scale write path, bounded the prefix depth, and pruned top-N at every node. Say a few numbers: top-50 per prefix, 20-character cap, hourly full rebuild, a 2-minute trending feed.

The follow-ups are usually "now make it multilingual" (shard by language, one trie per language) and "now add spelling correction" (a character n-gram index over the query dictionary, applied only when the trie returns fewer than N results).

Practise this one out loud, with a timer. If you want to check your answer against the follow-ups an interviewer actually asks, the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the question breakdowns, and Interview Clozo is the real-time copilot this repo is maintained by.
