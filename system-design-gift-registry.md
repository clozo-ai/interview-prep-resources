# Design a gift registry and wish-list system: the system design interview breakdown

**The prompt:** "Design a gift registry for weddings and baby showers: the couple lists items across shops, guests mark what they bought, and nobody should accidentally buy the same thing twice."

The interview is about **a reservation that is not an order**, **inventory across external stores**, and **a social graph sharing a list with people you barely know**.

## 1. Clarify in one breath
- Actors: registry owner (the couple), guests, co-owners (partner, maid of honour), the store partners.
- Objects: `registry`, `registry_item` (product ref, desired quantity, reserved quantity, purchased quantity), `reservation` (guest, item, quantity held, expiry), `purchase` (confirmed bought), `guest_list` (access scopes).
- Targets: a guest can reserve without buying everything; the couple never receives ten blenders; a guest can change their mind and free the item.

## 2. Three numbers per item, not one
- Each `registry_item` tracks `desired`, `reserved` and `purchased`. A reservation is a **soft hold** by a guest for a quantity, with an identity and an expiry (e.g. 30 days) so an abandoned reservation does not block the gift forever.
- The invariant is `reserved + purchased <= desired`, enforced with a conditional update: `UPDATE registry_item SET reserved = reserved + ? WHERE id = ? AND reserved + purchased + ? <= desired`. The loser sees "someone just took the last one" and gets alternatives.
- Purchase confirmation converts a reservation into a purchase (releases reserved, increments purchased). It also works without a reservation — a guest marks "I bought this elsewhere" — because in real life that happens constantly.

## 3. Reservations are the privacy boundary
- Who made a reservation must be hidden from everyone except the registrar and the reserver: otherwise the surprise breaks. The public list shows "reserved" or "still available", never by whom.
- Multiple guests can co-reserve an item with a quantity: the list shows remaining count only, and each reserver sees their own reservation.

## 4. Items from external shops
- Product references are by store SKU or a URL; the registry stores a snapshot of title, image, price at the time of adding, and refreshes it periodically. A price change at the shop is not a correctness problem for the reservation — the guest buys from the shop anyway.
- The shop's stock is not authoritative for the registry: if the shop is out of stock, the guest can mark "bought it elsewhere" and the reservation flow needs that path.

## 5. Access and sharing
- A registry has an access scope: public link, link with a password, or invited guests only. A share link carries an opaque token so it cannot be enumerated; guests do not need accounts to reserve — a name and an email is enough, verified lightly.
- Co-owners can edit items and see purchases; guests see only availability. That is a role check on the registry, not just a token check.

## 6. Notifications and the day after
- The couple gets a digest of reservations, not individual alerts, because the surprise is not meant to be a notification stream.
- After the event, the registry can close: remaining items become "still wanted", reservations expire, and the list becomes a purchase history for thank-you notes (guest names are visible to the owners only).

**Trade-offs to name:** reservations with expiry (simple, occasionally frees an item someone thought was held) vs no reservations (guests duplicate gifts); anonymous reservations (surprise) vs named (better gift accounting); no-account guests (frictionless) vs verified accounts (less spam).

## 7. Follow-up that separates candidates
"A guest reserved the last stand mixer, never bought it, and the registry said reserved for weeks; another guest gave up and bought a kettle instead." Answer: reservations expire and release capacity through a sweeper; the list displays a "reserved" badge with no owner, and the couple can clear a reservation (nudging the reserver by email) without seeing a purchase.

Full breakdown in the repo: `system-design-gift-registry.md`.
