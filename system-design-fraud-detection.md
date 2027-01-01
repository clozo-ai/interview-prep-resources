# Design a payment fraud detection system: the system design interview breakdown

**The prompt:** "Score every card payment for fraud in under 100 milliseconds. Design the system."

The trap is jumping to "train a model". An interviewer wants the **serving path**, **the features**, and **what happens while the model is unsure**.

## 1. Clarify in one breath
- Volume: 5k payments/sec, 100ms p99 budget for the whole decision (including bank round trip).
- Decision options: approve, decline, or **step-up** (send a 3DS challenge / OTP). Three outcomes, not two.
- Freshness: the model must see what happened on this card in the last 60 seconds — a nightly batch feature store is not enough.
- Cost of errors: a false decline loses a customer; a false approve loses money. Ask which is worse for this business.

## 2. The request path (the part that gets graded)
1. Payment service calls the fraud service synchronously with a deadline. **If the fraud service is slow or down, the default must be "approve" or "step-up" — never a stall.** Circuit breaker, fallback rule.
2. Fraud service builds a feature vector: card/customer history (from a low-latency store), device and IP (velocity counters in Redis), merchant risk profile, and the request's own shape (amount, currency, country mismatch, time since last txn).
3. Score: a simple, fast model (gradient boosted trees) or a rules engine first, then the ML model. Rules catch known-bad immediately and are explainable.
4. Compare score against thresholds → approve / step-up / decline. Log the **full feature vector and score** with the decision id for training and disputes.

## 3. Features — the part interviewers probe
- **Online features** (Redis, <5ms): count of txns on card in last 5m/1h/24h, sum of amounts, distinct merchants, distinct countries, failures since last success.
- **Offline features** (feature store, pre-computed): customer tenure, average ticket, chargeback history, merchant chargeback rate.
- **Streaming features** computed from a log: "device seen on 3 different cards today" — the classic fraud signal that only exists if you join streams by device.
- Keep a **point-in-time** offline store so training features match serving features; mismatch there is the #1 silent bug in fraud ML.
- A sneaky but real one: the model must not use features that are only available *after* the decision (label leakage), e.g. "was the txn charged back".

## 4. Feedback loop (the answer that separates seniors)
- Labels arrive **weeks late** (chargebacks). So there is no live feedback; you retrain on a schedule (daily/weekly) and use **delayed-label** training sets.
- Analysts review the "step-up" bucket and mark true/false positives — that becomes the freshest label source.
- **Adversarial drift**: fraudsters adapt. Monitor feature distributions and the approve rate per segment; alert when they move.
- Never let a model's own approval decision determine the data it trains on without correction — declined transactions are not "good" just because no chargeback arrived. Add a small random-approval sample.

## 5. Reliability and scale
- Stateless scoring service, horizontally scaled behind the payment gateway; features in a low-latency store with local read replicas per region.
- Velocity counters in Redis with atomic `INCR` and TTL; sharded by card hash; if Redis is down, fall back to rules only (approve small amounts, step up large ones).
- The scoring service must be **deterministically reproducible**: same feature vector + same model version = same decision, so disputes can be answered months later. Version the model and store the version with every decision.

## 6. Follow-ups you should expect
- *"How do you deploy a new model safely?"* Shadow mode (score but don't decide) → champion/challenger on a small slice → monitor false-decline and fraud-loss curves → full rollout. Rollback is a config flag.
- *"How do you stop fraud rings across many cards?"* Graph features: shared device, shared address, shared IP subnet. Build a graph job in batch and store per-card neighbourhood counts.
- *"How is this different at 1M/sec?"* Precompute more, batch feature lookups into one round trip, and move rule evaluation into the edge gateway.
- *"What do you show the customer?"* A reason code they can act on ("unusual location — confirm it's you") which is why step-up beats a blunt decline.

The answer that lands: synchronous scoring with a hard deadline and a fallback, online + offline features with point-in-time correctness, three outcomes, and delayed-label retraining.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=fraud-detection)*
