# Design a library catalogue: the system design interview breakdown

**The prompt:** "A public library system with 300 branches shares one catalogue. Patrons search the holdings, place holds on a book when every copy is out, and borrow and return at any branch. Design it."

The interview is about **bibliographic records versus physical copies**, **a holds queue with a fair order**, and **stock that moves between branches**.

## 1. Clarify in one breath
- A **title/work** (the book) is not a **copy/item** (that physical book on that shelf). One work has many items, each at a branch, each with a barcode and a status.
- **Search** is over works; **availability** is over items ("3 of 5 copies available at Central").
- A **hold** queues a patron for the next copy that becomes free — usually with an allowed pickup branch.
- Borrowing rules: loan period, renewal limit, overdue fines; returns come back at a **different branch** than they went out (that's the logistics).

## 2. Catalogue model
- `work(id, title, authors, isbn, subjects, …)`; `item(id, work_id, branch_id, barcode, status in {available, on_loan, in_transit, on_hold, lost}, condition)`.
- **Search index over works**, not items — one title should not appear 300 times in results. Availability is attached at render time as a **per-branch count**, from the item store or a short-lived cache.
- Works are shared across branches; only item rows carry branch. That single decision keeps the catalogue one record instead of 300 copies.
- Editions, translations and ISBN-13/10 are the messy bit: cluster them under a work with a visible "editions" list rather than merging blindly.

## 3. Borrowing and returning
- **Borrow** is a conditional transition: `UPDATE item SET status='on_loan', loan_id=… WHERE id=? AND status='available'` — the constraint again stops two people borrowing the last copy at the same instant.
- A **loan** row has `due_at`, `renewals_used`; renewing extends if there is no hold waiting on that item (the queue wins over the borrower's renewal — say that).
- **Return** at any branch: the item becomes `in_transit` back toward its home branch **unless someone is waiting for it** (then it's routed to the hold's pickup branch).
- **Fines** are computed from `due_at` and the return timestamp, with a grace policy at the branch level.

## 4. The holds queue
- Queue per **work** (not per item): `holds(work_id, patron_id, placed_at, pickup_branch, status)` ordered by `placed_at` (or by patron category, a real policy).
- When an item becomes free (a return or a new copy), **allocate it to the head of the queue**: item becomes `on_hold` with an expiry (e.g. 3 days to collect) and a shelf location. Expiry passes the item to the next in line.
- **Fairness and visibility**: patrons see their position, and position is computed as count of earlier active holds — a query, not stored ranks.
- **Bulk holds** ("all copies of this work") are what a work-level queue naturally supports.

## 5. Search and scale
- Full-text search over works with facets (branch, format, year, language), backed by a search engine and re-indexed on catalogue change.
- The hot read is "is it available near me?" — a **count per (work, branch)** cache, updated when item status changes. It may be seconds stale; the borrow transaction is the truth.
- Mobile app users search on the go; a **Geo filter** ranks branches by distance.

## 6. Edges
- **Lost and damaged returns**: an item status with a fine or replacement charge.
- **Inter-branch delivery** is a mini freight problem — a transfer record per item with send/receive states.
- **Branch closures** and a book's "home branch" changing over time.

## 7. What separates a strong answer
Separating work from item so search is over titles while availability and locks are over copies, every borrow/hold transition as a conditional update so the last copy can't be double-issued, a work-level holds queue with item-level allocation and expiry, and treating returns at another branch as a transfer with a queue-aware routing decision.
