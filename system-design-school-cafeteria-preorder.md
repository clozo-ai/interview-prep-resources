# Design a school cafeteria pre-order system: the system design interview breakdown

**The prompt:** "Parents order lunch for their kids a week ahead and pay per meal. The kitchen needs counts per day per school by 8am, and students collect by tapping a card or showing a code. Design it."

The interview is about **a pre-paid booking with hard cutoff times, a kitchen that needs aggregated numbers, and a pickup that has to be quick and fraud-resistant**.

## 1. Clarify in one breath
- Actors: parent (browses menu, orders, pays, cancels), student (collects), kitchen (per-school daily production list), school admin (allergies, free-meal allowances), delivery driver (transfers from central kitchen).
- Objects: `menu cycle` (date, school, items, allergens, prices), `student` (school, class, allergy flags, balance), `order` (parent, student, date, items, status, paid), `meal ticket` (order line for a date, status: ordered / collected / cancelled), `allergen profile`.
- Targets: no order accepted after the cutoff (say 24h before) for a given day; the kitchen's count for tomorrow is a snapshot queryable at 06:00; pickup in under 2 seconds per child in a queue of 400; a cancelled meal is refunded or credited once.

## 2. Bookings are per day, not per order
- The unit that matters is `(student, date)` - one meal per child per day (plus optional snacks). Store an order header for payment but expand it into `meal ticket` rows per date; the cutoff rule is enforced on the ticket's date, not on the order's creation time.
- Ordering is a weekly basket: the parent picks meals for Mon-Fri in one checkout and pays once. Each ticket can be cancelled separately before its cutoff; the payment is the sum of active tickets, and changes create ledger adjustments rather than editing history.

## 3. Cutoffs and the kitchen production list
- The cutoff is a per-school, per-date config (24h before, or 8am for same-day "late orders" if the school allows). Enforcing it server-side on ticket creation/change is non-negotiable - the UI countdown is just a hint.
- At the cutoff, generate the `production list` per (school, date): total meals by menu item, dietary breakdown (allergen flags aggregated, not names), class-level counts for distribution. This list is an immutable snapshot with a version; a late change (allergy update, admin adds a pupil) is an addendum, not an edit.
- The kitchen dashboard reads the snapshot, not the live order tables - which is both faster and gives the kitchen a stable number they can print at 6am.

## 4. Pickup with a card or a code
- Each meal ticket has a state (`ordered`, `served`, `cancelled`, `absent`). At pickup, the student taps a card (NFC) or shows a QR: the point-of-sale reads the ticket for today and marks it served with the time. One serving per ticket by conditional update, so a double tap does not double-serve.
- The device at the serving line may lose network in a school hall; it caches today's tickets for its school and serves offline, syncing served events afterwards with client ids. Duplicate syncs are harmless by ticket id.
- Allergen safety: the ticket carries the student's allergen flags at order time, and the supply-list screen highlights the ones the kitchen marked. If the school updates an allergy after the meal is produced, the update creates an alert for the next meal.

## 5. Money, allowances and refunds
- A wallet model works better than per-order payments for schools with free-meal allowances and top-ups: parent balance, allowance credit (from the school), order debits, cancellation credits. Every movement is a ledger row with a reference to order or ticket, never an edited balance.
- Card payments top up the wallet once; day-to-day orders debit the wallet in the same transaction as the ticket insert. If there is an external payment processor, reconciliation runs nightly against settlement data; failed top-ups never credit the wallet.
- Refunds on cancellation: before cutoff, return to wallet immediately; a cancelled ticket never reaches the production list because the cutoff snapshot is taken after cancellations are closed.

## 6. Peak load and the school year
- The busy moment is Sunday evening when parents order the week, and 08:00 daily for kitchen snapshots and late changes. Order submission is a normal transactional path - thousands per hour is modest - but the kitchen snapshot job for hundreds of schools must finish before 06:00 and be idempotent on date.
- Term rollovers: menu cycles and stocks reset per term; orders do not carry over. Archived terms are read-only for reports (take-up rates, free-meal usage).
- Admin reporting: per school per day meals ordered vs served (absentees), revenue, allowance usage - a nightly rollup table, not live scans.

## 7. What the interview is really checking
- Tickets per (student, date) with server-enforced per-date cutoffs, not order-level cutoffs.
- Immutable production snapshot per school-day after cutoff, plus addenda.
- Pickup via conditional update, offline cached tickets with idempotent sync.
- Wallet ledger with allowance credit and idempotent payments; cancellation before cutoff only.
- Idempotent nightly rollups and per-term archives.

**Trade-offs to name:** pay per order (simple, many small payments) vs wallet top-up (fewer payments, ledger complexity); live count for kitchen (fresh) vs snapshot after cutoff (stable, needs addenda); offline pickup (works in a dead hall) vs online-only (simpler, fragile); exact allergen names on list (clear) vs aggregated flags (privacy, faster).

## 8. Follow-up that separates candidates
"A parent orders Friday's meal on Thursday at 5pm when the cutoff was Thursday at 8am, and the kitchen has already printed its list." Answer: the order API rejects the ticket as past cutoff with a clear reason (or accepts it as a 'late' ticket if the school enabled late orders); a late ticket lands in an addendum version of the production list, increments the kitchen count on the dashboard with a visible 'late' marker, and is reconciled in the daily ordered-vs-served report - the original snapshot stays as printed.

## 9. The 60-second summary
Orders expand into meal tickets keyed by (student, date) with server-side cutoffs per school-date; after the cutoff a versioned production snapshot is generated for the kitchen with allergen aggregates; pickup marks tickets served by conditional update, works offline with cached tickets and idempotent sync; money moves through a wallet ledger with allowance credits, idempotent top-ups and cancel credits before cutoff only; nightly idempotent rollups feed admin reporting and term archives.
