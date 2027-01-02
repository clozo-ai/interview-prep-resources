# Design a read-later (save-for-later) service: the system design interview breakdown

**The prompt:** "Users save web articles, videos and posts from a browser extension and mobile share sheet, and read them later, offline, with highlights. Design it."

The interview is about **a personal content pipeline: fetch and clean an arbitrary web page, store a readable copy, sync it across devices, and keep it searchable**.

## 1. Clarify in one breath
- Actors: reader (saves, reads, highlights, tags, archives), browser extension and mobile share sheet (clients), the fetch/parse pipeline, the search index.
- Objects: `save` (user, url, canonical url, title, excerpt, status, tags, added_at, archived_at), `article` (clean HTML, plain text, images manifest, readability metadata), `highlight` (user, article, offsets, text, note), `tag`.
- Targets: save returns in under 300ms (the fetch happens later); a saved article is readable within seconds; offline reading on mobile; highlights sync across devices without conflicts.

## 2. Saving is a write-ahead enqueue
- The client posts the URL (plus any context the page gives it, like a title and selected text). The API writes the `save` row immediately with status `pending_fetch` and returns the id. A dedupe check on `(user_id, canonical_url)` means saving the same page twice updates the existing row instead of creating a duplicate.
- Canonicalization: strip tracking parameters and fragments, follow redirects later, and reconcile `http` vs `https` and mobile vs desktop domains on the fetched final URL. Save the original and the canonical form.
- The fetch pipeline is a queue: worker fetches the page with a browser-like user agent (and a fallback headless render for JS-heavy pages), extracts the main content (readability algorithm), downloads images into object storage behind a CDN, and stores the cleaned HTML and plain text. Status moves `pending_fetch` -> `ready` or `failed` (with a reason).

## 3. The parsing pipeline and its failure modes
- Many pages need their own treatment: paywalls, infinite scroll, video pages (store metadata + transcript if available), PDFs (extract text), newsletters. Detect content type and branch.
- Extraction quality matters: run a readability pass, store a confidence and support a user "reader vs original" view. A save that cannot be parsed is still saved as a bookmark with the original title and link, never lost.
- Fetch politely: obey robots where it matters, rate limit per domain, timeout and retry with backoff, and cache by canonical URL so ten users saving the same viral article cause one-ish fetch.
- Immutability: the saved copy is a snapshot of the page as it was. If the user re-fetches (or the article is updated) it is a new version of `article`, with the old one kept for highlights to keep pointing at the same offsets.

## 4. Sync across devices and offline reading
- Each user has a sync stream: saves, archives, tags, highlights are events with a per-user monotonic version. Clients pull "everything since version N" and push their local changes as events with client ids; the server resolves by last-writer-wins on the event and the client re-applies.
- Offline reading: the mobile app downloads the clean HTML plus image manifest when on wifi (or on demand), and caches text for full-text search locally. The reader opens the stored copy, so no network is needed to read.
- Highlights are anchored to text offsets plus a short quote for re-anchoring when the copy is refreshed; multiple devices editing the same highlight converge via the version stream.

## 5. Search and organisation
- Full-text search over the cleaned plain text: a search index per user, updated when an article becomes `ready` or a highlight is added. Search is scoped to the user's own content, so the index is naturally partitioned by user id.
- Tags are a simple many-to-many table with rename that updates existing rows (or a tag id with a display name). Filters over `(user_id, status, added_at)` and tags cover "unread", "archived", "tag:python".
- Recommendations ("you might like") are optional and feed from the same tags; do not build them in the first 30 minutes.

## 6. Storage, retention and cost
- Cleaned HTML and text are small (tens of KB); images are the expensive part (hotlinked vs downloaded). Two strategies: hotlink images with a manifest (cheap, breaks offline) or store a downscaled copy in object storage (offline-safe, storage cost). A reasonable default is to download images below a size threshold and keep a manifest for the rest.
- Paginated archive: archive hides from "unread" but keeps everything searchable. Permanent delete removes the row and the objects (with a short grace period).
- A saved-but-never-opened item costs storage for a long time; a job can drop the heavy image copies after N months of no reads while keeping the text.

## 7. What the interview is really checking
- Save is a fast enqueue, not a synchronous fetch; dedupe on canonical URL.
- An asynchronous, polite fetch/parse pipeline with per-domain limits, caching and failure handling that never loses a save.
- Snapshot immutability and versioned article copies so highlights stay anchored.
- Per-user sync stream with client ids and last-writer-wins for offline edits.
- Per-user search index, tags, and a sensible storage policy for images.

**Trade-offs to name:** store images (offline-safe, cost) vs hotlink (cheap, not offline); fetch on save (fresh, slow) vs on open (fast save, delay); server-side reader HTML (consistent) vs client-side reader mode (less infrastructure, inconsistent across devices); global article cache keyed by URL (efficient) vs strict per-user isolation (privacy, more storage).

## 8. Follow-up that separates candidates
"A user saves a paywalled article on the phone while offline, highlights part of it, then opens the laptop where the same article is already saved." Answer: the phone queues the save and highlight events locally with client ids and pushes them when online; the server creates the save (or matches the canonical URL), applies the highlight by quote anchor against the same article version, and the laptop pulls the version stream and shows the highlight; if the highlight was made on a re-fetched version, the quote anchor is used to re-locate the text in the stored copy.

## 9. The 60-second summary
Saves are fast, deduplicated on canonical URL, and written as pending; an asynchronous fetch pipeline extracts the readable content, stores a snapshot and downloads selected images; sync is a per-user versioned event stream with client ids so devices converge and offline edits work; full-text search and tags are partitioned by user; highlights anchor to text offsets with a quote fallback; storage policy keeps text forever and trims heavy images for items nobody reads.
