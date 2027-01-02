# Design a fraud detection graph: the system design interview breakdown

**The prompt:** "Design a system that spots fraud by looking at relationships — shared devices, cards, addresses and phone numbers between accounts — and scores a transaction in under 200 ms."

The interview is about **graph features at transaction latency**, **a signal that changes the risk decision rather than replacing it**, and **analysts in the loop**.

## 1. Clarify in one breath
- Input: a transaction event (user, card, amount, merchant, device, IP, timestamp).
- Output: a risk score and reasons within the payment timeout, plus a case for review when the score is in the grey zone.
- The graph is the differentiator: a fresh account looks fine alone but shares a device with ten charged-back accounts.
- Targets: p99 latency < 200 ms, scoreable even when the graph store is degraded, explainable decisions.

## 2. The graph model
- Nodes: user, card (tokenised), device fingerprint, address, phone, email, merchant, IP subnet. Edges: `used`, `owns`, `shipped_to`, `paid_with`, each with first/last seen and count.
- Edge events come from many services through a stream; a graph writer keeps the adjacency store up to date, and keeps **time-windowed** views (last 7 days, last 90 days) because old links are weaker evidence.
- Entity resolution is explicit: a card token belongs to one user, a device may belong to many. Merging users is a recorded decision, never silent.

## 3. Features at scoring time
- Precomputed neighbourhood features in a low-latency store: degree, number of distinct users on this device, chargeback count in the 2-hop neighbourhood, velocity per card, shared-address fan-out.
- A few computed on the fly from the request itself (amount vs user's mean, geo distance from last transaction).
- Every feature carries the graph snapshot time it was computed from, so a score is reproducible.

## 4. Scoring and decisioning
- Rules for hard stops (blocked card, sanctioned country) evaluated first; then a model (gradient boosted trees are enough) over the features produces a score.
- Decision bands: approve, review, decline. The bands are configuration per merchant and product, reviewed with the risk team.
- Reasons returned with the score (top features) so support and analysts can explain a decline.

## 5. The analyst loop
- Grey-zone cases go to a review queue with the sub-graph rendered around the transaction; analyst decisions are labels, and labels feed retraining.
- Case outcomes come back from the payment network as chargebacks weeks later; they are joined by transaction id and become ground truth — so the label table must keep the original transaction and feature snapshot.

## 6. Latency and degradation
- Scoring service calls the feature store with a hard timeout; on timeout it uses a fallback set of features (velocity only) and marks the score as degraded rather than failing the payment.
- The graph store is behind a read-only cache; the writer is asynchronous and eventual. A just-created account may be missing edges for seconds — acceptable, and stated.
- One writer per entity partition avoids two writers racing on the same adjacency list.

## 7. Trade-offs to name
- **Eventual graph vs synchronous writes:** synchronous edges are always fresh and slow the payment; async is fast and slightly stale.
- **More hops vs cost:** 2-hop features are powerful and expensive; 1-hop plus a few 2-hop counters is the usual compromise.
- **Model-driven vs rules:** rules are explained to regulators easily; models catch more. Keep both, rule first.

**The one line to land:** fraud detection is a graph feature pipeline with a hard latency budget, where the graph is refreshed asynchronously and every score is stored with the snapshot that produced it.
