# Design an internal knowledge base: the system design interview breakdown

**The prompt:** "Design the wiki a 10,000-person company uses for docs, runbooks and onboarding: nested pages, search, permissions per team, and an audit trail."

The interview is about **hierarchical permissions, a search index that stays fresh under edits, and keeping a rich-text editor collaborative without losing work**.

## 1. Clarify in one breath
- Actors: author, reader in a team, admin, auditor.
- Objects: `space` (a team's area), `page` (parent_id, title, body, version), `page_permission`, `comment`, `attachment`.
- Targets: read p99 < 300 ms; edit conflict-free for 1–3 simultaneous editors; full-text search within 5s of publish; every view and edit attributable to a user for audit.

## 2. Content model
- Pages form a tree per space; the URL is a path, but the **identity is the page id** — renaming a parent must not break links, so links store the id and redirect old slugs (301) using a `page_slug_history`.
- Body is rich-text JSON (blocks), not HTML: it renders consistently across clients and lets you compute diffs and extract headings for the table of contents. Store the JSON and a rendered HTML cached copy.
- Attachments live in object storage keyed by content hash; the page references hash and filename. Deleting a page does not delete the attachment until no page references it (ref-count sweep).

## 3. Editing and versions
- Every save appends a `page_version` (body, author, timestamp, summary); the current page points at the latest. This gives history, diff and restore for free.
- For simultaneous editing, either **CRDT/OT** (Yjs-style doc per page via a websocket, with periodic snapshots) or optimistic concurrency with a version check on save (the simpler "who saves last wins, with conflict banner" mode). Say which one the prompt needs: runbooks for one author → optimistic is enough; meeting notes → CRDT.
- Autosave to a websocket session every few seconds so a closed laptop does not lose 10 minutes of writing; the draft is namespaced by `(page_id, user_id)`.

## 4. Permissions
- A page inherits from its parent unless `page_permission` overrides; effective permission is the nearest ancestor rule for the user's groups. Compute it on write into a cached `effective_acl` per page, and invalidate the subtree when a rule changes (a subtree may be huge — do the invalidation lazily by version counter on the space).
- Permission checks happen on the **read path per page**, and search results must be filtered too: index each page with the group ids allowed, and the query filters by the user's groups (or post-filters top K, which leaks counts — prefer index-side filter).

## 5. Search
- On publish, emit a change event; a worker renders text, chunks by heading, embeds (optional) and reindexes into the search engine with `(page_id, space_id, acl_groups, title, body)`; delete the old doc by id. Idempotent on event id so a retried publish does not duplicate.
- Ranking: title match > heading match > body; recency and page views as tie-breakers. Include "last edited" and the author in results — the user is looking for the most current runbook.
- Suggest-as-you-type on titles (prefix index), not full-text, to keep latency under 50 ms.

## 6. Audit and lifecycle
- Append-only `audit_event` (who viewed/edited/shared/deleted what, when, from where) written async via the event stream; retention per compliance policy (e.g. 2 years).
- Stale-content detection: pages with no edit and no view in 12 months get flagged, and runbook pages expired by an `owner_review_due` date prompt the owner — this is the feature that makes a knowledge base survive.

**Trade-offs to name:** CRDT (seamless co-editing, infra) vs optimistic lock (simple, conflicts); inherited ACL (simple model, expensive invalidation) vs per-page ACL (explicit, no inheritance UX); index-side permission filter (correct, larger index) vs post-filter (smaller, leaky).

## 7. Follow-up that separates candidates
"A public link is shared for one page of a private space, and 5 minutes later the page is moved under a parent that a group cannot see." Answer: the share token is its own grant (a capability on the page id) independent of parent inheritance; the move changes the effective ACL for editors but the token holder still gets read-only on that page only, and the audit log records the view.

Full breakdown in the repo: `system-design-knowledge-base.md`.
