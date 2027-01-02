# Design Pastebin: the system design interview breakdown

**The prompt:** "Design a service where anyone can paste text, get a short link, and set an expiry. Reads vastly outnumber writes. Some pastes go viral."

The interview is about **content-addressed storage, cheap high availability reads, and abuse control on an anonymous write API**.

## 1. Clarify in one breath
- Actors: anonymous writer, reader, owner (optional account), admin.
- Objects: `paste` (id, content, syntax, expiry, visibility, created_at), `paste_revision` (if editable), `paste_view`.
- Targets: a paste up to 1 MB; read latency p99 < 100 ms; a paste read 10M times in an hour must not fall over; expired pastes deleted within a day (soft delete first).

## 2. Writes: accept, hash, store
- The POST body is the paste. Compute a **content hash (SHA-256)**; store the blob under `blobs/{hash[0:2]}/{hash}` so identical pastes share one object and storage is naturally idempotent. The short id is a separate random/sequential token mapped to the hash.
- Short ids: random 7-char base62 (62^7 ≈ 3.5 trillion) avoids enumeration and needs no coordination; a sequential counter with base62 is shorter but leaks volume and invites scraping — name the trade-off.
- Write path: API → metadata row (Postgres) with `status=active`, blob to object storage or SSD-backed volume, then return. Do the blob first, row second, so a crash leaves an orphan blob (sweep nightly by reference count) rather than a row pointing at nothing.

## 3. Reads: the whole game
- Read path: `GET /{id}` → cache lookup (Redis or CDN edge) → miss: metadata row → blob → cache with TTL aligned to expiry. Store rendered HTML for the first few requests (cheap CPU) and serve that from the edge.
- **Viral pastes** are the point: a hot key must not be the reason the shard melts. Use a per-id request coalescing lock (singleflight) on the cache fill, and serve stale-while-revalidate so a 60s-old copy is returned while a refresh happens in the background.
- Expiry: `expires_at` checked on read (serving 404 past expiry even if the row still exists) and a **reaper job** deletes expired rows/blobs in batches; the CDN is purged lazily by the 404-on-expiry check, not by enumerating edge nodes.

## 4. Abuse: the anonymous API is the attack surface
- Rate limit **per IP and per /24** on writes (token bucket), plus a per-paste size cap and per-day quota. Anonymous paste sites are used for spam links and piracy dumps: scan content for URLs, keep a deny list of domains, and require a captcha only above a challenge threshold rather than for everyone.
- Keep an append-only **audit log** of create/delete with the IP hash, so takedown requests (DMCA) can be honoured: `DELETE` sets status `removed`, keeps the blob for the legal window, and the reaper's retention differs for removed vs expired.

## 5. Syntax highlighting and previews
- Highlight on the server lazily (first request) and cache the HTML; doing it on every read burns CPU that the edge can serve for free. Trust the language hint from the user only after whitelisting it.
- Charset and content-type: always serve as `text/plain` unless the user picks a language; never let user content be served as `text/html` from the main domain or you have stored XSS. Serve raw content from a separate origin (e.g. `raw.example.com`) or with `Content-Disposition` and a strict CSP.

**Trade-offs to name:** random vs sequential ids (enumeration vs length/coordination); blob dedupe (storage) vs deletion complexity (ref-counting); edge caching (fast, viral-proof) vs purge difficulty on delete; captcha for all (clean) vs threshold (frictionless).

## 6. Follow-up that separates candidates
"Someone deletes a paste that was read a million times." Answer: mark the row removed, return 404 at the metadata layer, purge only the specific edge key (or let TTL expire it) and delete the blob only when nothing else references the hash — deletion is a metadata operation, not an object-store purge storm.

Full breakdown in the repo: `system-design-pastebin.md`.
