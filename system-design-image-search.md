# Design visual search (find similar images): the system design interview breakdown

**The prompt:** "A shopping app lets users upload a photo and get back visually similar products. There are 200 million product images. Return the top 20 in under a second, and a new product should be searchable within a few minutes."

Embeddings are the easy part. The interview is about the vector index, the filtering, and the freshness of new images.

## 1. Clarify in one breath
- Query is an image → top-K nearest images → products, filtered by category/availability/region.
- 200M vectors, 512-2048 dims. Recall matters more than exactness: "visually similar" tolerates ~90-95% recall@20.
- Adds can arrive continuously; deletes (sold out, removed item) must disappear from results almost immediately.
- Latency budget: 100 ms for embedding inference, 50-150 ms for the vector search, the rest for reranking and response.

## 2. Pipeline — indexing
- **Ingest** a product image: resize/normalize, run it through the same embedding model used at query time, store the vector in the vector index keyed by product_id, store the image itself in object storage / CDN.
- **One model, one version.** Query and index must come from the *same* model version. Tag every vector with `model_version`; when the model is upgraded, backfill a new index alongside the old and cut over behind a flag (dual-read compare in shadow mode).
- **Metadata goes to a separate store** (Postgres or a doc store): category, price, availability, region, image URL. The vector index holds only `product_id` + vector (+ maybe category for pre-filtering).
- **Batch backfill** for the 200M: embarrassingly parallel workers, GPU batchers, write to the index in shards. New items go through a queue → embedding worker → index with upsert.
- **Deletes/updates:** index upsert with a `tombstone` or just delete by id; queries also filter against a small live "available ids" set (Redis/Postgres) so a deleted item that is still in the index for a few seconds never shows up in results.

## 3. The vector index choice
- **HNSW** (e.g. hnswlib, Qdrant, pgvector `hnsw`, Milvus): best recall/latency at moderate memory; graph in RAM. 200M × 512 dims × 4 bytes ≈ 400 GB raw vectors — shard across nodes by `product_id` hash or by category.
- **IVF-PQ** (Faiss): partition into lists with k-means, compress vectors with product quantization. Uses far less memory (PQ compresses 512-dim float32 to 64 bytes), but recall drops unless you probe many lists or rerank with full vectors.
- **The practical answer:** IVF-PQ to narrow 200M → a few thousand candidates cheaply, then exact rerank with the full vectors or an HNSW tier. Or shard HNSW and merge top-K from each shard.
- **Shard + merge:** every shard returns its local top-K (say 50), the coordinator merges and keeps the global 20. More shards = more fan-out latency but linear scaling.

## 4. The query path
1. Client uploads the image → object storage (or sends bytes directly to the search API).
2. Embedding service (GPU or ONNX on CPU) produces the vector in ~50-100 ms.
3. **ANN search** for top-K (K ≈ 100-200, not 20) with optional metadata pre-filter (category, region).
4. **Post-filter and rerank:** drop unavailable, dedupe near-identical images, optionally a second-stage ranker (cross-encoder or a simple colour/attribute re-scorer).
5. Return 20 with image URLs from the CDN.

- **Pre-filter vs post-filter:** filtering on category first is good for accuracy (you retrieve the neighbours you actually want); but ANN + strict filter can starve results if the filter is too narrow. A common pattern: over-fetch K×10 and filter, then fall back to a filtered brute-force on the category shard if too few survive.

## 5. Freshness: "searchable in minutes"
- New product → queue → embed (~1-2 s) → upsert into the index. HNSW inserts are fast (milliseconds) and visible immediately; IVF needs to be assigned to a list — fine, it's an insert, no retraining. List centroids are retrained rarely (nightly) with the index serving throughout, so truly-new clusters wait for the next training; acceptable for product images.
- A small **"recent items" buffer** searched by brute force covers items from the last hour if the main index lags.

## 6. Follow-ups to be ready for
- *"Exact duplicate images?"* — Perceptual hash (pHash/dHash) on ingest dedupes exact dupes and near-dupes before they enter the vector index; combine with the vector search at query time.
- *"What embedding model?"* — A CLIP/SigLIP-style dual encoder (image + text in one space) so you get "search by text" for free. State the dimension (512) and that the model is frozen at a version.
- *"How do you evaluate quality?"* — Offline: recall@K against a labelled set of similar pairs, and click-through on live traffic. A/B test thresholds and rerankers.
- *"What about adversarial or wrong queries?"* — Low-confidence threshold on the top distance → fall back to "no close match" + popular items.
- *"Cost?"* — Embedding is a one-off per image; the index in RAM is the real cost (400 GB); PQ trades memory for recall. Shard only what is hot by region.

## 7. What to say first
"Two pipelines. Offline: embed every product image with one frozen CLIP-style model, shard the 200M vectors into HNSW or IVF-PQ indexes, and keep the metadata in a normal database with a live availability check. Online: embed the query image, ANN search top-200 per shard, merge, filter by category and availability, rerank, return 20. New images enter through a queue in seconds; deletes are filtered live so a sold-out product never shows up. Model versions are tagged so an upgrade is a shadow-index backfill and a cutover."
