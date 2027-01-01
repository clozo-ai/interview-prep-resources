# Design a real-time leaderboard: the system design interview breakdown

**The prompt:** "Design a leaderboard for a mobile game with 50 million players. Show the top 100 and a player's own rank in under 100 ms."

The trick is that one sorted set can't hold 50M players on one machine comfortably and stay fast under writes. The answer is sharding plus a coarse top level.

## 1. Clarify
- 50M players, ~5M daily actives, score updates ~20k/sec at peak.
- Read: top 100 global, rank +/- 5 around a player, friends leaderboard.
- Freshness: a few seconds of staleness is fine.
- Score is a number; ties broken by earliest reach.

## 2. Single-node baseline (say it first)
Redis `ZADD` + `ZREVRANK` is O(log N) and fine up to a few million entries. It's the right answer for small games - then say why it breaks here: 50M members in one sorted set is tens of GB and one hot key.

## 3. Sharded design
- **Hash players into K shards** (say 1024), each shard a Redis sorted set holding its slice of players.
- An update goes to the player's shard only: `ZADD shard_i score player_id`.
- Top 100 global: each shard keeps its own local top 100 (cheap, `ZREVRANGE 0 99`). A **merger** reads the 1024 local top-100 lists (or a precomputed merged top list refreshed every second by a background job) and produces the global top 100.
- Player rank: rank within the shard (`ZREVRANK`) + an offset. To get the offset without scanning all shards, keep a **periodic snapshot**: every 30s each shard reports how many players it has above score buckets, or simply store the shard's sorted score boundaries. Rank = sum of counts from shards with higher scores + local rank. That's the piece most candidates miss.

## 4. Handling the write rate
- 20k updates/sec don't all need to hit Redis immediately. Batch per player: keep the latest score in a short in-memory buffer (or Kafka partition by player_id) and flush every 1-2s. One player's 10 updates in a second become one `ZADD`.
- For very hot shards (one whale with a huge score), keep a **top tier** in memory: only players above a threshold.

## 5. Friends leaderboard
Separate, tiny: on request, read the player's friend list (a few hundred ids) and look each up via `ZSCORE` in a pipeline, sort client-side.

## 6. Trade-offs to name
- Exact rank costs more than approximate rank; snapshot offsets give you O(shards) rank instead of O(N).
- Staleness window (1-2s) is the price for batching.
- Redis persistence: a leaderboard can be rebuilt from the event log if it's lost; say so instead of over-engineering replication.

## Follow-ups
- *"Top 10 by country?"* Shard key becomes (country, player); the same merger runs per country.
- *"Score decays over time?"* Store a score that's a function of time (e.g. score - lambda*age) or a scheduled job that re-scores; say which is cheaper.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=leaderboard)*
