# Design object storage: the system design interview breakdown

**The prompt:** "Design an S3-like object store: buckets and objects, PUT and GET of files up to 5 TB, durability of 11 nines, versioning and lifecycle rules."

The interview is about **big immutable blobs, metadata as a separate database, and how durability is actually achieved with replication or erasure coding**.

## 1. Clarify in one breath
- Actors: client (SDK/HTTP), bucket owner, lifecycle job.
- Objects: `bucket` (namespace), `object` = `(bucket, key)` → immutable blob version + `object_meta` (size, etag, content-type, version_id, created_at, storage class).
- Targets: PUT a 1 GB object in a single request (or multipart), GET at line speed; 11 nines durability; list objects by prefix; strong read-after-write for new objects (S3's modern guarantee).

## 2. Split data plane and metadata plane
- **Blobs** are stored in a flat content store on storage nodes, chunked (e.g. 64 MB chunks or fixed-size 1 MB blocks), each chunk named by its content hash or a random id. Blobs are immutable: an overwrite creates a new version, which is what makes versioning cheap.
- **Metadata** is a strongly consistent store (sharded SQL or a KV like etcd/DynamoDB): key → ordered list of versions (id, size, etag, chunk manifest, storage class). List by prefix is a range scan on the key order, so the metadata store must keep keys sorted — a range-partitioned B-tree, not a hash table.
- PUT protocol: initiate → upload chunks in parallel (multipart, each part with a part number and checksum) → complete with the list of part ETags; the complete call atomically writes the metadata row, so a half-uploaded object is never visible.

## 3. Durability: replication vs erasure coding
- Replication ×3 in different racks/AZs: simple, survives 2 failures, but 3× storage.
- **Erasure coding** (e.g. Reed-Solomon 10+4): 14 shards across failure domains, any 10 reconstruct the object — 1.4× storage for the same 4-failure tolerance. The catch is reconstruction cost on read failure and on repair, and small objects suffer padding, so use replication for small objects and EC for large ones.
- Durability is a **repair loop** as much as a scheme: a scrubber (background integrity check) reads checksums and rebuilds lost shards, and node failure triggers re-replication to restore the redundancy level. "11 nines" is the result of that loop running constantly, not a property of the first write.

## 4. Consistency and versioning
- Immutable blobs + a single metadata row per object means reads of a new version are linearisable for free: the metadata pointer is the commit point. Delete without versioning is a metadata delete plus deferred blob GC; with versioning it appends a delete marker.
- Lifecycle rules (expire after N days, move to cold storage) are a scanner over metadata ordered by `(bucket, age)`; transitions rewrite the storage class field and enqueue a background move between tiers.
- Idempotency for retries: each PUT carries a client request id; the metadata store records it per key for 24h so a retried complete does not create a duplicate version.

## 5. Serving reads fast
- Small object reads hit metadata + one blob; front the hot objects with a CDN and let GETs return a presigned URL to the CDN so the storage nodes see byte traffic once. Range GETs map straight onto chunk offsets in the manifest.
- The chunk manifest lets the server stream a large object in parallel from many storage nodes, bounded by the client's read-ahead; and it lets a partially failed read retry a single chunk instead of the whole file.

## 6. Security and access
- Auth: presigned URLs (HMAC over bucket, key, expiry, method) so the client talks to the blob store without a session; bucket policies are evaluated at the metadata layer before any blob is touched.
- Encryption at rest per object with a KMS key; the chunk store sees only ciphertext.

**Trade-offs to name:** replication (fast repair, 3×) vs erasure coding (1.4×, CPU/rebuild cost); strong metadata consistency (single store, contention) vs eventual listing (cheap, surprises); content-addressed blobs (dedupe) vs per-object keys (simpler GC).

## 7. Follow-up that separates candidates
"A 100 GB object is uploaded, then the client deletes it 1 minute later and lists the bucket." Answer: the complete call wrote the metadata row, the delete appends a delete marker (or removes the row), listing reads metadata and no longer shows it, and the blobs are reaped asynchronously once no manifest references them — the user-visible delete must not wait on deleting 400 GB of chunks.

Full breakdown in the repo: `system-design-object-storage.md`.
