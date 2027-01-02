# Design an ebook lending library: the system design interview breakdown

**The prompt:** "Design a digital library where members borrow ebooks. A publisher allows 5 simultaneous copies of a title across all libraries, so a book can be unavailable."

The interview is about **scarce licences as concurrency-controlled inventory**, **reading progress across devices**, and **expiring loans that must actually expire**.

## 1. Clarify in one breath
- Actors: member, librarian, publisher (licence owner), reading app.
- Objects: `title`, `licence` (copies, term), `loan`, `hold`, `reading_progress`, `bookmark`.
- Targets: no more active loans than licensed copies, loans end on time even if the client is offline, a member sees a truthful "available / wait list" state.

## 2. The licence is the concurrency primitive
- A `licence` row says a library may lend N copies of a title until a date. The active loans for a title must never exceed N.
- Model copies as `loan_slot` rows `(title_id, copy_index)` with a **unique constraint on active loan per copy** — either a partial unique index on `(title_id, copy_index) WHERE returned_at IS NULL`, or a row-level lock on the licence counter (`UPDATE licence SET active = active + 1 WHERE id = ? AND active < copies`). Both are correct; name which one and why.
- Borrowing is a transaction: check entitlement and quota per member, take a copy, create the loan with `due_at`, write an outbox event for the reading app. A member limit (5 loans) is another conditional increment on the member row.

## 3. Expiry without a cron you have to trust
- The loan has `due_at`. Expiry is enforced **lazily and eagerly**: any read of the loan checks `now > due_at`, and a scheduled job at `due_at` releases the copy and, if a hold exists, grants it. Idempotent release keyed by loan id means a late job or a double run is harmless.
- The reading app gets an offline-capable lease (a signed token with `expires_at`) so it can show the book without calling home, and refuses to open after the lease ends when it next has network. Pick a small grace window and state it.
- Auto-renewal is allowed only if no one is waiting: renew checks the hold queue in the same transaction as the extension.

## 4. Holds and the wait list
- When no copy is free, a hold is queued per title with a position derived from creation time and an optional fairness property (e.g. one active hold per member). When a copy frees, the next hold becomes a 48-hour **offer**; the member is notified and an expired offer moves to the next.
- Queue positions are a read model over the holds table, not stored counters that drift when someone cancels.

## 5. Reading state across devices
- Progress is per member per title: `(member_id, title_id, position, percentage, updated_at, device_id)`. Last-write-wins on timestamp is acceptable for a page number, but store the position as a character offset or CFI rather than a page index so font changes do not corrupt it. Bookmarks and highlights are append-only lists with client-generated ids, merged by id, so annotations never get lost.
- Syncing is a delta pull: "everything for this title changed since X". When two devices conflict, the reader offers "jump to furthest position", not a silent overwrite.

## 6. Publishers, returns and reporting
- Loan counts per title per period feed publisher reports and royalties; the report reads from an append-only `loan_event` log so late returns do not rewrite history.
- Early returns release the copy immediately and are a first-class event. A licence expiring mid-loan is honoured for active loans, and new loans stop — say this.

**Trade-offs to name:** copy-slot rows (simple unique constraints) vs counter with row lock (fewer rows, hot row under load); server-enforced expiry (safe) vs client lease (offline reading); global wait list (fair) vs per-library lists (local, easier to game).

## 7. Follow-up that separates candidates
"Ten thousand members put the same bestseller on hold at 9am and the first copy frees at 9:00:01." Answer: hold creation is an append to a queue (no per-title lock contention if sequence is time-based), and granting is a single conditional claim on the head of the queue, so exactly one offer is issued.

Full breakdown in the repo: `system-design-ebook-lending.md`.
