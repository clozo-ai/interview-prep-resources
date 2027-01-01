# Design a file sync service (Dropbox-style): the system design interview breakdown

**The prompt:** "Design Dropbox. A 2 MB file changes on my laptop and appears on my phone in a few seconds."

The answer lives in three places: the sync protocol, the block store, and the metadata store. Say those three words early and the rest follows.

## 1. Clarify
- 500M users, 100M DAU, ~1 TB metadata, 1 EB stored. Average file 500 KB, max 5 GB.
- Writes: a few million edits/sec globally at peak; one client's edit is rare compared to reads.
- Consistency: per-folder ordering matters; a client can be seconds behind.
- Offline editing must merge, not overwrite.

## 2. The sync protocol (the heart of it)
- Client watches the filesystem, computes a **content hash of each file**, and splits large files into **4 MB blocks** (content-defined chunking so an insert doesn't reshuffle every block).
- Only changed blocks are uploaded. Each block is stored **content-addressed** by its hash - identical blocks across users are stored once (dedupe for free).
- Upload goes to a **presigned object-store URL**; the metadata service is never in the data path.
- Metadata: a **journal per user (namespaced)** - an ordered log of operations (add block, create revision, rename, delete) that clients tail. Client applies ops in order; conflicts are detected by hash mismatch.

## 3. Storage tiers
- **Block storage:** S3-like object store, immutable, keyed by block hash. Cheap, scales horizontally, replication is the store's job.
- **Metadata DB:** a relational store (or sharded MySQL) for namespaces, file trees, revisions, share ACLs. Far smaller than block data; needs transactions.
- **Notification service:** long-poll or WebSocket to tell clients "there are new journal ops". Don't push the ops themselves over the socket - the journal is the source of truth.

## 4. Conflict handling
- Two devices edit the same file before syncing: the second client sees its base hash is stale. It doesn't overwrite - it uploads the new version as a **conflicting copy** ("file (conflicted copy).docx") and lets the user merge. Auto-merge is a product decision layered on top (e.g. document formats that support it).
- Deletes: tombstones in the journal; block GC happens only after no revision references the block.

## 5. The questions that separate candidates
- *"What happens on first sync of a 1 TB folder?"* Hash locally, upload blocks with bounded parallelism, resume per-block on failure - blocks are idempotent by hash.
- *"How do you avoid re-uploading after a rename?"* Renames are metadata-only ops; block hashes are unchanged.
- *"How big is the journal?"* Compact it: snapshots of the tree plus a recent log; a new client bootstraps from a snapshot.

---
*More breakdowns like this: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=repo&utm_campaign=repo-guides&utm_content=file-sync)*
