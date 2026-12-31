# Design a rate limiter - a 10-part interview breakdown

*Part of the free [Interview Prep Resources](https://github.com/clozo-ai/interview-prep-resources) hub. Long-form version with a Redis Lua example: [Hashnode](https://sounak-bhattacharya.hashnode.dev/design-a-rate-limiter-a-10-part-system-design-interview-breakdown).*

## 1. The question

"Design a rate limiter that allows at most 100 requests per user per minute across a cluster of API servers."

## 2. Why interviewers ask it

It's a compact test of five things: can you pick the right algorithm, do you understand distributed state, can you reason about atomicity, what do you do at the edges (fail-open vs fail-closed), and can you state complexity without being prompted.

## 3. What a weak answer looks like

- Jumps straight to "use Redis" with no algorithm.
- Counts requests in a dictionary inside one server and calls it distributed.
- Ignores race conditions between read and increment.
- No answer for "what if Redis is down?".
- Can't explain why the algorithm it chose fits the requirement (burst vs smooth).

## 4. How to approach it

Clarify first: global limit or per-server? Fixed window acceptable or must bursts be capped to the exact rate? What happens when the limiter itself is unavailable — reject (fail-closed) or allow (fail-open)? Then: choose algorithm → storage → atomic update → key design → headers → failure handling → scale.

## 5. The optimal solution (token bucket)

Token bucket is the usual right answer: it allows bursts up to the bucket size while enforcing an average rate.

- Bucket per user with capacity `B` and refill rate `r` tokens/sec. A request takes one token.
- Example for 100 req/min: `r = 100/60 ≈ 1.67`, `B = 100`.
- Store `{tokens, last_refill_ts}` per user key. On request: refill by `min(B, tokens + (now − last) × r)`, then if `tokens ≥ 1` decrement and allow.

**Atomicity.** The read-modify-write must be one operation. In Redis, a Lua script runs atomically on the server:

```lua
-- KEYS[1] = user key; ARGV = [now_ms, rate_per_ms, capacity]
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(b[1]) or tonumber(ARGV[3])
local ts = tonumber(b[2]) or tonumber(ARGV[1])
local refill = math.max(0, tonumber(ARGV[1]) - ts) * tonumber(ARGV[2])
tokens = math.min(tonumber(ARGV[3]), tokens + refill)
if tokens >= 1 then
  redis.call('HSET', KEYS[1], 'tokens', tokens - 1, 'ts', ARGV[1])
  return 1
else
  redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[1])
  return 0
end
```

- Keys expire (`PEXPIRE`) after the bucket is full again so idle users are evicted.
- Return headers `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After` on 429.
- Key by user ID (or API key), plus an endpoint dimension if limits differ per route.

**Failure handling.** If the Redis call fails, most APIs fail-open (serve traffic) and log; payment/anti-abuse endpoints may fail-closed. Say which you'd pick and why.

**Scale.** A single Redis with persistence is enough for most products; for very high throughput use sharded Redis (hash by key → no cross-shard ops needed for token bucket) or a local token bucket synced periodically (approximate but fast). The limit-check path is O(1) time and O(1) memory per active key.

## 6. Alternative approaches

- **Fixed window counter**: simple (`INCR key`, `EXPIRE 60`), but admits 2× the limit across a window boundary.
- **Sliding window log**: exact, uses a sorted set of timestamps per user; memory grows with the limit.
- **Sliding window counter**: weighted average of current and previous window; good compromise, slight approximation.
- **Leaky bucket**: smooths output to a constant rate; good for protecting downstream services.

## 7. Complexity

Token bucket: O(1) time, O(1) space per key. Sliding log: O(1) add (sorted set), O(log N) eviction, O(N) memory per user.

## 8. Follow-up questions

- "What if a user opens 1,000 connections from 20 IPs?" → key choice: user + IP dimension, or trust the authenticated principal.
- "How do you make it multi-region?" → per-region buckets with a shared budget, or consistent hashing + eventual sync; accept approximation and explain.
- "How do you avoid Redis being a single point of failure?" → replicas + fail-open fallback, or local token bucket with sync.
- "How would you test it?" → clock injection, concurrent request tests against the Lua script, boundary tests at 60.0s.

## 9. What the interviewer is evaluating

Whether you can pick the algorithm from requirements, reason about atomicity in a distributed store, state failure policy explicitly, and keep the data model small. Communication matters: clarifying questions before design, trade-offs before code.

## 10. Further practice

- Design a distributed rate limiter with a per-tenant weight (some tenants cost 5 tokens per request).
- Add a "burst quota" that resets every hour on top of a per-minute limit.
- Explain why `INCR` + `EXPIRE` in two commands has a subtle bug (crash between them) and fix it.
