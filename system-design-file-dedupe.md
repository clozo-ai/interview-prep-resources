# Design file deduplication for a Dropbox-style storage service: the system design interview breakdown

**The prompt:** "Users upload files — 500 million of them, mostly photos, many identical. You want to store each unique chunk once, and still let a user's folder look like it has its own copy. How do you build that?"

The interview is not really about hashing. It is about what happens when you *delete* a file another user shares a chunk with, and what happens when two uploads race.

## 1. Clarify in one breath
- Files are immutable once uploaded; the same content uploaded twice is still two *logical* files in two folders.
- Chunks are 4 MB (fixed size, so identical content dedupes across different files). Variable size gives better dedupe but a bigger index.
- Read path must be fast: sync clients download chunks by hash, not by file.
- Scope matters: global dedupe (across all users) saves the most space but leaks a little ("is this file in the system?") and complicates deletion. Per-user dedupe is simpler and private — a fair default to state, then add global as a follow-up.

## 2. The data model
- **Chunk store (content-addressed):** key = `sha256(chunk)`. Stored once in object storage at `chunks/<hash[:2]>/<hash>`; the hash *is* the address, so a read is a single lookup with no index.
- **Chunk table:** `(hash, size, refcount, last_verified_at)`. Refcount is what stands between dedupe and data loss.
- **File table (logical):** `file_id, owner_id, name, parent, version, status`. A file is a point-in-time list of chunk hashes.
- **File-chunk table:** `(file_version_id, index, hash)`. This is the manifest.
- **Folder tree** is separate; folders are metadata, not content.

## 3. The upload path (the part that actually gets asked)
- **Client chunks the file** and hashes each chunk, sends the list of hashes to `POST /upload/check` first.
- **Server replies with what is missing.** Every hash the server already has is a *zero-byte upload* — the classic "the server told me it has my chunk" shortcut. The client uploads only the missing chunks directly to pre-signed object-store URLs.
- **Race:** two clients check at the same time, both think chunk X is missing, both upload it. The object key is the hash, so the second write is the same bytes — harmless. But the *refcount* increment must be idempotent per upload session: a `chunks_uploaded(upload_id, hash)` row with a unique key means the second increment for the same session is a no-op. Increment refcounts in the finalize transaction, not at upload time.
- **Per-chunk integrity:** client sends the chunk hash, server verifies on intake (stream it through the same hash) before it counts. Fail → 400, client re-uploads. Hash mismatch means the file is corrupt before storage, not after.
- **Finalize** writes the manifest (file + ordered chunk list + refcount bumps) in one DB transaction, then flips the file from `uploading` to `ready`. Until ready, nobody can download a half-file.

## 4. The delete path (where dedupe bites)
- **Deleting a file does not delete chunks.** It decrements each chunk's refcount in a transaction. Only when refcount hits 0 does the object become a deletion candidate.
- **Have a grace period.** Put zero-ref chunks on a `pending_delete` list and actually delete after 7-30 days. Undo-delete of a file then becomes a re-increment, and a race where a chunk is being re-uploaded at the same moment cannot lose data.
- **Race to guard:** the re-upload/increment must happen inside the same transaction that checks `pending_delete`, or the deleter can remove an object a new upload just re-adopted. Lock on the chunk row (`SELECT ... FOR UPDATE`), or increment with a conditional update that clears `pending_delete`.
- **Garbage collection sweep** runs offline, deletes zero-ref, non-pending chunks, and a separate scrubber re-hashes a sample of stored objects to find bit rot.

## 5. Sync clients and sharing
- **Sync delta** is a manifest diff: the client asks "what changed in this folder since cursor C?" and gets new `file_version_id`s and their chunk lists. Client downloads only missing chunks, by hash.
- **Sharing a folder** is a permission on the tree node, not a copy. If the recipient is offline, a copy of the manifest references the same chunks — still one copy on disk.
- **Encryption:** if files are encrypted client-side, the hash is over ciphertext so dedupe still works within the user's own data; global dedupe across users leaks equality unless you use convergent encryption (key derived from content) — mention the trade-off, don't over-engineer.

## 6. Follow-ups to be ready for
- *"How do you know a hash is the same content?"* — SHA-256 collision is negligible; the practical risk is a client bug sending the wrong hash. Verify on intake and a background scrub catches drift.
- *"Refcount table is a bottleneck?"* — It's a hot-row problem only for famous chunks (a common 1 MB logo). Shard counters by `hash` and aggregate, or simply accept it: one row per chunk, increments are short transactions.
- *"What if a chunk is 4 MB and only 3 MB arrived?"* — The object store write is atomic per key with checksum; a partial upload never finalizes, so the hash never gets a refcount.
- *"Dedupe across users — privacy?"* — A user can tell whether a file is already stored (upload instant). If that matters, scope dedupe per tenant and require the same tenant for cross-file dedupe.
- *"Which chunk size?"* — Fixed 4 MB is simple and good for large media; smaller (256 KB-1 MB) dedupes more for documents; content-defined chunking (rolling hash) survives insertions at the start of a file, at the cost of a lot of compute.

## 7. What to say first
"Content-addressed chunks: the SHA-256 of the chunk is the storage key, so identical chunks are one object. The file is a manifest of chunk hashes. Upload does a check call first, the client only sends missing chunks, refcounts are bumped idempotently in the finalize transaction, and delete just decrements — zero-ref objects wait out a grace period before a sweep removes them, so undo and re-upload races are safe."
