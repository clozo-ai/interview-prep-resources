# Design search ranking: the system design interview breakdown

**The prompt:** "You have a search box over a catalogue of 10M documents. Design the ranking system — how results are ordered, and how it improves over time."

The shape is **a learning-to-rank pipeline**: retrieval gets candidates, a ranking model orders them, and logged clicks feed the next model. The interviewer is testing whether you can talk about the loop, not just the model.

## 1. Clarify in one breath
- Retrieval and ranking are separate stages: retrieval is cheap and returns a few hundred candidates; ranking is expensive and only scores those.
- Signals available at query time: the query text, the user's history, the document's features (freshness, popularity, quality score), and match features (BM25 score, term overlap, title match).
- Objective: not clicks alone — a click on a stale, shallow result is a bad outcome. Agree on a proxy: satisfied click (dwell time above threshold, no immediate reformulation) and good-abandonment.

## 2. The two-stage serving path
- **Stage 1, retrieval:** inverted index (or vector index for semantic recall) returns top ~500 by lexical/semantic score. Recall is the only job here; do not rank here.
- **Stage 2, ranker:** a gradient-boosted tree model (or small neural model) scores each candidate with ~50–100 features. Latency budget: a few tens of ms for the whole batch — score in one batched call, not per document.
- Below the ranker, a cheap business-rule layer: dedupe near-identical docs, demote blocked domains, pin exact-title matches. Rules are for policy; the model is for relevance.
- Cache the top query→result list for a short time when the query has no personalisation, but not for the user-specific path.

## 3. Features and freshness
- Three families: query features (length, intent class, whether it looks navigational), document features (age, click-through rate, quality score, length), and **cross features** (BM25, title match, query-term coverage).
- Popularity and CTR features must be computed on a lagging window (e.g. 7-day) and stored in a feature store so training and serving read the same definition. This is where most ranking bugs come from.
- Avoid features that are only known after the click is logged (position itself) unless handled explicitly.

## 4. Training data and bias
- Labels come from impression logs: for each (query, doc) shown, was it clicked and did the user stay? This is **position-biased** — results shown higher get clicked more regardless of relevance.
- Handle it: either train with inverse-propensity weighting (weight = 1 / probability of examination at that position) or use a pairwise objective that compares clicked vs unclicked results from the same query, correcting for position.
- Keep a small set of human relevance judgements (graded 0–3) as a holdout to check the model is not just chasing clicks.
- Negative sampling matters: easy negatives come from random unclicked docs, hard negatives from docs that were shown and skipped.

## 5. The feedback loop and the eval
- Log impressions with the full feature vector and rank position, so the next training set is a replay of what actually happened.
- **Offline eval:** NDCG on human judgements, plus online metrics. Online eval: **interleaving** or an A/B test with a primary metric (satisfied clicks per search) and guardrails (zero-result rate, latency, abandonment).
- Watch for feedback loops: the model only learns about docs it shows. Add a small exploration slice (random 1–2% of results from rank 2–5) to keep unbiased data flowing.

## 6. Follow-ups you should expect
- *"How do you rank a brand-new document with no click history?"* Cold-start features (content match, category priors, author quality) and a small exploration budget so it gets impressions.
- *"Can you use an LLM to rerank?"* Yes, as a final reorder of the top 20–50; the latency and cost budget decides how deep. Keep the tree ranker for the full candidate list.
- *"How do you deploy a new model safely?"* Shadow scoring on live traffic, then a 5% A/B, then ramp, with an automatic rollback if the guardrail metrics move.
- *"Multi-language or multi-tenant?"* Share features, add locale as a feature and train per-locale heads when volumes justify it.
- *"Someone searches a competitor's name."* Policy layer, not the ranker — pin or demote by rule.

## 7. What good sounds like
"Retrieval pulls a few hundred candidates cheaply; a GBDT ranker batch-scores them on query, document and match features from a shared feature store; a rules layer handles policy; position-biased clicks are corrected with inverse-propensity weighting and checked against human judgements; and the model ships through shadow, A/B and ramp with exploration to keep the next training set unbiased."
