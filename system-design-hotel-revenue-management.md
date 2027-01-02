# Design hotel revenue management: the system design interview breakdown

**The prompt:** "A hotel chain wants a system that sets room prices every night, reacts to competitor rates and demand, and never sells a room below a floor. Design it."

The interview is about **a pricing model that is explainable**, **how decisions become recommendations a revenue manager can trust**, and **feedback loops that must not run away**.

## 1. Clarify in one breath
- Output per hotel, per room type, per stay date: a recommended nightly rate (and constraints like min-stay) that is pushed to the booking channel.
- Inputs: own availability and pickup pace, historical demand, events and seasonality, competitor rates (scraped or from a rate-shopping feed), costs and floor prices.
- Decision-support first: humans approve or auto-approve within guardrails.

## 2. Forecast before price
- For each (hotel, room type, stay date) forecast demand and unconstrained demand at the current price: occupancy, pickup curve (how bookings arrive as the date approaches), cancellation rate, no-show rate.
- Model is trained per hotel segment with pooled features (day of week, lead time, events, local holidays). A forecast is a distribution, not a point: price decisions need the uncertainty.
- Backtest on historical dates with the price that was actually offered; report error by segment, and re-train on a schedule with a frozen evaluation window.

## 3. Price as an optimisation with guardrails
- Each stay date has `floor_price` (cost-based and policy), `ceiling_price`, and `rate_fence` rules (min stay, non-refundable vs flexible, member rates).
- Candidate prices from a small grid around last price; for each, expected revenue = demand(price) × price × rooms available. Choose the best subject to guardrails.
- Every recommendation stores its **reason**: inputs snapshot, forecast, chosen price, candidate prices, constraints that bit. The revenue manager can see why the price moved.

## 4. Doing it at scale
- Nights × room types × hotels is large but bounded: compute the full grid nightly in batch (partition by hotel), and run an incremental pass when availability or competitor rates change materially.
- Idempotent per `(hotel, room_type, stay_date, run_date)`; a rerun overwrites the same recommendation row.
- Push rates to the channel/PMS through a queue with a rate-change audit: what was sent, when, and whether the channel acknowledged. Aggregators cache rates; send only deltas beyond a threshold to avoid rate-shopping noise.

## 5. Feedback loops and fairness
- Lowering a price changes the demand you observe, so naive retraining learns from its own actions. Keep a small randomised exploration share (some dates priced within a band) to retain counterfactual data.
- Rate parity: charging different prices per channel can breach parity clauses; the rule engine checks parity before publishing.
- Competitor scraping is unreliable (missing, stale, rate-shopped). Treat competitor rate as a feature with a freshness flag; never let a missing scrape drive a price drop by itself.

## 6. Monitoring
- Track forecast error, price change volume per day, share of dates pinned at floor or ceiling, and revenue per available room against a control that keeps last year's strategy.
- Alerts: a date whose recommendation jumps more than X% without an input change, or a channel that stopped acknowledging rate pushes.

## 7. Trade-offs to name
- **Rules-based vs model-based:** rules are explainable and safe for special dates; models capture pace - combine them, rules as guardrails.
- **Nightly batch vs continuous repricing:** batch for the base price, event-driven for material changes.
- **Auto-approve vs human approval:** auto-approve inside a narrow band around the last approved price, escalate bigger moves.

## What the interviewer listens for
- Forecast as a distribution feeding an explicit optimisation with floors and ceilings.
- Every recommendation stored with its inputs and reason.
- Idempotent nightly batch keyed by date and hotel, with delta pushes to channels.
- Awareness of feedback loops, parity, and stale competitor data.

**An event is announced 30 days out and your forecast shoots up for that weekend. Which inputs would you let move the price before any bookings arrive, and how do you avoid pricing on a rumour?**
