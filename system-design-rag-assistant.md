# Design a RAG assistant over company docs: the system design interview breakdown

**The prompt:** "Design a chatbot that answers employees' questions from our wiki, policies and tickets, with citations, and says 'I don't know' instead of guessing."

The interview is about **ingestion freshness, retrieval quality as a measurable system, and refusing to answer — which is a design decision, not a prompt line**.

## 1. Clarify in one breath
- Actors: employee (asker), doc owner (source system), admin (permissions), the LLM.
- Objects: `document` (source, id, version, acl_groups), `chunk` (doc_id, text, embedding, headings path), `answer` (question, retrieved chunks, citations, confidence, model).
- Targets: a doc edit searchable within 5–10 minutes; p95 answer < 4s streamed; citations must point at a real chunk; no answer from a doc the asker cannot open.

## 2. Ingestion: the part people underestimate
- Connectors pull each source (wiki, Drive, ticket system) by change token/cursor, not by full crawl; normalise to text + heading tree + metadata (source, url, updated_at, owner, acl_groups) and **hash the content**. A changed hash creates a new `document_version`; unchanged is skipped.
- Chunk by structure, not by character count: split at headings and list boundaries, target ~400–800 tokens with 10–15% overlap, and **prefix each chunk with its heading path** ("Payroll > Leave > Sick leave") — that context is what makes a fragment retrievable and answerable.
- Deletes must propagate: a nightly reconcile compares source ids against the index and removes or tombstones what disappeared, otherwise the bot confidently cites a policy you deleted last month.

## 3. Permissions travel with the chunk
- The asker's identity is part of the query. Store `acl_groups` on every chunk (flattened at ingest from the doc's effective permissions) and **filter in the vector store at query time** — not after retrieval. Post-filtering top-K leaks existence and quietly shrinks the result set to nothing for some users.
- If a chunk's source permissions changed, its acl field must change too: re-emit chunks on permission-change events, otherwise the index is a slow leak.

## 4. Retrieval: hybrid, then rerank
- Dense vector search alone misses exact terms (policy numbers, product codes, acronyms); run **BM25 + embeddings in parallel** and fuse with reciprocal rank fusion. Then a cross-encoder or small reranker on the top 20–30 to pick the best 4–6 — that rerank step is usually the single biggest quality win.
- Query rewriting helps multi-hop questions ("what is the cap on it?"): one cheap model call to rewrite the question using the last two turns and to expand acronyms. Cache rewrites per conversation turn hash so a retry is free.
- Context budget: send the top chunks with their citation ids, tell the model to answer only from them and cite ids inline, and return the retrieved chunk list with the answer for the UI.

## 5. "I don't know" is a threshold, not a sentence
- If the best reranker score is below a threshold, or the retrieved chunks fall under it, answer with "not found in the docs, here are the closest pages" — never let the model free-associate. Log these misses; they are the backlog of gaps in the docs.
- Evaluate offline: a labelled set of 100–200 questions with the expected source chunk; measure **recall@k of retrieval**, answer faithfulness (does the cited chunk actually support the sentence) and citation accuracy. Change chunking or the reranker against that set, not by vibes.

## 6. Serving and cost
- Cache embeddings of the query by normalised text; stream the answer; keep the model call out of the request's critical path where possible.
- Per-conversation trace (retrieved chunks, scores, model, tokens) is your debugging story: when someone says "the bot is wrong", you can see whether it was retrieval, reranking, or the model ignoring context.

**Trade-offs to name:** small structured chunks (precise retrieval, lost context) vs large (context, noise); rerank (quality, +200 ms) vs top-K only (fast, noisier); filter-at-query (safe, needs acl sync) vs namespace per team (simpler, duplicates); per-user index vs shared index.

## 7. Follow-up that separates candidates
"Finance edits a payroll policy and asks why the bot still quotes the old number." Answer: webhook from the source triggers a re-hash of that document (or the cursor poll catches it within minutes); the new version re-chunks, re-embeds and upserts with the same chunk keys, so stale chunks are replaced atomically per document, and old versions are tombstoned — while the answer trace for the old answer still points at the old version for audit.

Full breakdown in the repo: `system-design-rag-assistant.md`.
