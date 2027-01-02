# Design an ad budget pacing system: the system design interview breakdown

**The prompt:** "Advertisers set a daily budget. Design the system that decides how much of it to spend each hour so the budget is spent smoothly across the day and never overspent."

The interview is about **a control loop over spend**, **overspend that cannot be undone**, and **reacting fast to traffic without oscillating**.

## 1. Clarify in one breath
- Inputs: campaign daily budget, flight dates, historical spend curves, live spend counters, bid requests.
- Output: a pacing multiplier (or an allowed spend rate) used by the ad server to decide whether to bid and how much.
- Targets: daily spend within ±5% of budget for smooth campaigns, zero overspend, adapt to a traffic spike within minutes.

## 2. The core idea: spend the budget along a curve
- Compute a target spend curve for the day from historical traffic shape (hour-of-day weights) with a safety shape for new campaigns (flatter).
- Each campaign has a remaining budget and a remaining expected traffic weight; the target rate for the next minute is `remaining_budget × weight(next minute) / remaining_weight`.
- Pacing factor = target rate / predicted available spend at full bid rate; the ad server multiplies its bid or throttles participation by this factor.

## 3. Counters must be near-real-time and conservative
- Spend events are emitted by ad servers as they charge; counters are aggregated in a fast store (minute buckets) plus an in-flight estimate from servers that have not reported yet.
- Because counters lag, the pacer spends against `spent + in_flight`, and in-flight is an upper bound from each server's un-reported spend window, which biases toward under-spend rather than overspend.
- At the end of the day, a hard cap check rejects any bid that would push `spent + in_flight` over budget — the last line of defence against overspend.

## 4. Control loop design
- A pacing loop runs per campaign every minute: read spend, compute the factor, smooth it (exponential moving average with a cap on change per minute) so a single traffic dip does not slam the multiplier.
- If a campaign is far behind (spend < 50% of expected by noon), allow the factor to rise above 1 up to a configured maximum; if it is ahead, throttle harder.
- Bursty campaigns with a small budget need a shorter loop and a tighter cap, because one minute of free spending is a large fraction of the day.

## 5. Scale and storage
- Millions of campaigns: pace only campaigns active today; the loop is sharded by campaign id, and each shard holds its campaigns' state in memory with a checkpoint to a durable store every few seconds.
- Spend events flow through a partitioned log keyed by campaign id so a shard sees its own campaigns in order and can aggregate without cross-shard joins.
- The pacing factor is pushed to ad servers through a fast config distribution path (a replicated KV store with a short TTL), with a safe default (factor from the last known good value) if the pacer is unreachable.

## 6. Failure modes and budgets
- **Pacer down:** ad servers fall back to the last factor and the hard cap; spend may undershoot, never overshoot.
- **Counter lag spikes:** in-flight bound grows, the loop under-spends; a reconciliation pass replays the spend log to correct the counter.
- **Mid-day budget change:** recompute the curve from now with remaining budget and remaining weight; never spend backwards.
- **Overspend:** if the hard cap fails, record the overspend as a credit on the advertiser's next invoice and alert — name it, because overspend is a business fact.

## 7. Trade-offs to name
- **Fast loop with more oscillation vs slow smooth loop:** minute-level loops handle spikes and can swing; EMA smoothing keeps delivery even at the cost of slower reaction.
- **Per-campaign pacing vs portfolio pacing:** per-campaign respects each budget; portfolio pacing (across a campaign group) boosts delivery but lets one campaign starve another.
- **In-memory state with checkpoints vs a database per tick:** in-memory is fast and needs recovery logic; a database tick is simple and too slow at millions of campaigns.

**The one line to land:** pacing is a per-campaign control loop that converts remaining budget into a target spend rate along the day's traffic curve, spending against an upper-bound in-flight estimate with a hard cap behind it.
