# Design a container registry: the system design interview breakdown

**The prompt:** "Design a container image registry like Docker Hub or ECR. Developers push and pull images of hundreds of megabytes, CI pulls the same base images thousands of times a day, and an image layer must never be corrupted or partially served."

The interview is about **content-addressed blobs, the manifest/tag layer on top, and a pull path that is mostly read amplification of big immutable files**.

## 1. Clarify in one breath
- Actors: CLI/CI pushing and pulling, registry API, blob storage, a CDN/edge cache, auth (token service), GC.
- Objects: `blob` (content-addressed by sha256 digest, immutable), `manifest` (a JSON listing layer digests + config digest, itself a blob with a digest), `tag` (mutable pointer name -> manifest digest), `repository` (namespace/name), `upload session`.
- Targets: push 1GB image in seconds on a fat pipe; pull latency dominated by storage/CDN; pull-through for popular base images; no torn or corrupt blob ever; digest verified on pull.

## 2. Content-addressed storage is the core
- Every blob is stored by its digest (sha256 of bytes). Push is two-phase: start an upload session, stream chunks (resumable, with content-range), and on completion the registry verifies the computed digest matches the claimed one, then commits. Identical layers across images are stored once - dedupe is free because the name is the hash.
- Blobs are immutable. Nothing ever updates a blob in place; a new layer is a new digest. That makes caching and CDN trivial and eliminates torn reads: a reader either finds the full blob (digest verified) or gets 404.
- Blob storage: object storage (S3-like) as the backing store; registry nodes are stateless metadata + redirect. For big blobs, either the registry streams from object storage or issues a redirect to a pre-signed URL so the client reads directly from storage/CDN.

## 3. Manifests, tags and the pull algorithm
- A manifest references layers by digest and a config blob by digest; the manifest's own bytes hash to a manifest digest. A tag is a mutable pointer to a manifest digest; pushing the same tag moves the pointer (and is recorded with a timestamp for audit and pull-by-tag caching).
- Pull: resolve tag -> manifest digest (or use a digest directly), fetch manifest, fetch config, then fetch layers in parallel; layers already present locally are skipped by digest. Optional: a manifest list for multi-arch (client picks the platform manifest).
- Tag mutability and caching: clients that pull by tag can get a stale cached manifest from a CDN; set short cache TTL on tag lookups or require digest pulls in CI for reproducibility, and invalidate tag caches on push (or give tags a version/etag).

## 4. Auth and access control
- Token-based auth: login exchanges credentials for a short-lived scoped token (repository:pull, repository:push) issued per request or per session; the registry verifies the token signature and scope, no user DB in the hot path.
- Repositories belong to namespaces (orgs/users) with roles (read, write, admin). Public repositories skip auth for pulls; private ones require a pull-scoped token per repository.
- Rate limits per account/IP on the API and on pulls of big blobs; quotas on storage and bandwidth per namespace.

## 5. Scale and pull throughput
- Reads vastly outnumber writes (CI pulls the same base images constantly), so put a CDN in front of blob and manifest GETs; blobs are immutable and content-addressed, so CDN caching is safe and needs no invalidation (except tag lookups).
- The registry API nodes only handle auth, manifest, and 307 redirects to blob URLs; the actual bytes come from CDN/object storage. This keeps API nodes tiny.
- Cross-region: replicate blobs lazily on first pull per region (pull-through cache), or replicate popular repos; a regional cache miss falls back to the origin region storage and fills the local cache.

## 6. Garbage collection and consistency
- A blob is reachable if some manifest (by digest, not tag) references it and that manifest is not garbage. GC marks from the set of live manifests (all referenced by tags or by retention rules), then deletes unmarked blobs after a grace period - the grace period matters because a push may upload a layer before its manifest is committed.
- Deleting a tag removes a pointer only; the manifest and its blobs become collectable when unreferenced. Because blobs are immutable, GC is the only writer that deletes, and it runs offline per repository or with a mark-and-sweep snapshot.
- In-flight uploads are separate: an upload session that is abandoned expires and its temp chunks are cleaned up.

## 7. What the interview is really checking
- Content-addressed immutable blobs + digest verification, and the dedupe that falls out of it.
- Resumable two-phase upload, manifests and tags as the pointer layer, pull-by-digest vs pull-by-tag caching.
- Stateless API nodes redirecting to CDN/object storage; auth via scoped short-lived tokens.
- Mark-and-sweep GC with a grace period for in-flight pushes.
- Rate limits and pull-through caches for scale.

**Trade-offs to name:** redirect to pre-signed URL (API nodes cheap; client must follow redirect) vs proxy stream (single path; nodes carry bandwidth); tag TTL caching (fast; stale tags) vs no cache (consistent; hot API); push dedupe by digest (cheap storage; GC complexity) vs per-repo blobs (isolation; duplication); global object store (simplest; cross-region latency) vs regional replicas (fast pulls; replication cost); immutable blobs only (no torn reads) vs mutable layers (never do this, but name why not).

## 8. Follow-up that separates candidates
"A push uploads 40 layers, the manifest is rejected (bad schema), and the developer walks away; the next day GC runs." Answer: uploads are committed as blobs as they finish; the manifest never commits, so those blobs are unreachable. GC's mark phase collects manifests reachable from tags (and retention), sees these blobs unmarked, and after the grace period deletes them. The grace period protects layers that were uploaded for a manifest that commits a minute later during GC.

## 9. The 60-second summary
Blobs are immutable and addressed by sha256, uploaded in resumable two-phase sessions and verified on commit; manifests list layer digests and are themselves blobs; tags are mutable pointers with short cache TTL; pull resolves manifest then fetches layers in parallel from CDN/object storage, API nodes only redirect; auth is short-lived scoped tokens; GC is mark-and-sweep from live manifests with a grace period; per-account rate limits and pull-through regional caches keep CI fast.
