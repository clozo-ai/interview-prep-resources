# Design surge pricing: the system design interview breakdown

**The prompt:** "Design surge pricing for a ride-hailing app: when demand outruns supply in an area, the multiplier goes up."

The trap is "compute demand/supply and multiply". The interviewer wants the **loop**: how often you recompute, how you avoid price oscillation, and how the rider's quoted price stays honest between quote and charge.

## 1. Clarify in one breath
- Unit of pricing: a **grid cell** (a few hundred metres) per time window of 1-2 minutes.
- Signals: open requests, idle drivers, completed rides, cancellations, per cell, in real time.
- Constraint: the multiplier is capped (say 3x) and the rider sees the price **before** they request.
- Fairness: the multiplier is per cell, not per rider; no personalisation unless you can defend it.

## 2. The pipeline
1. **Events**: every ride request, accept and driver ping goes to a log (Kafka) keyed by cell id.
2. **Windowed aggregation**: a stream job (Flink-style, 60s tumbling window) computes per cell: requests, idle drivers, accept rate.
3. **The multiplier**: a ratio with a dampener, `surge = clamp(1 + k * (demand - supply) / max(supply, 1), 1, 3)`. Add hysteresis: move up in steps of 0.2 and hold for two windows, or it oscillates every minute.
4. **Publish**: multipliers land in a small in-memory store (Redis) keyed by cell, TTL three windows. The quote service reads it on each quote.
5. **Quote pinning**: when a rider gets a quote, store `(user, cell, multiplier, quote_id, expires_at)`. The ride charges the pinned multiplier, valid for 60-90 seconds. Without this, the price changes while the rider is tapping "confirm".

## 3. What the interviewer pushes on
- **"Surge doesn't bring drivers?"** Then the loop is slow: driver incentives are a separate, slower signal (bonuses) fed from the same aggregates.
- **"Drivers drive into the surging cell."** That is the point, and it is why the multiplier must decay on the next window (drop faster than it rises).
- **"How do you avoid charging 3x for a 200m ride?"** Minimum fare and a cap on total price; surge applies to the distance component only.
- **"Consistency of the grid."** Cell ids come from a geohash at a fixed precision; a boundary-crossing ride uses the pickup cell only.

## 4. Failure modes
- Stream job lags: publish `last_updated` with each multiplier; the quote service falls back to 1.0 if the value is older than 5 minutes (honest, not stale high prices).
- Redis blip: multipliers are tiny, so cache them locally per quote-service pod (refresh every 5s) rather than hammering the store.

## The answer that lands
A 60-second windowed aggregate per cell, a dampened and capped multiplier with hysteresis, pinned quotes so the rider pays what they saw, and a fast decay so supply actually flows in.
