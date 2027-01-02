# Design a restaurant's digital menu: the system design interview breakdown

**The prompt:** "A chain of 4,000 restaurants publishes menus that differ by location, time of day, and delivery channel. Diners scan a QR code at the table. Prices and item availability change daily. Design it."

The interview is about **one structure, many views**, **cache-busting at the right granularity**, and **an availability signal that is allowed to be stale by a minute**.

## 1. Clarify in one breath
- **Menu** = sections → items → modifiers (size, add-ons, removal) with **prices per channel** (dine-in, pickup, delivery) and per location.
- **Availability** is separate from the menu: "86'd" items (sold out) change hourly, the menu structure changes monthly.
- The QR code encodes a **table or location id**, not a menu URL, so a reprint is never needed.
- Channels have different price books and sometimes different items.

## 2. Model: brand template + location overrides
- A **brand master menu** owns the canonical item ids, names, descriptions, allergens and modifier groups.
- A **location menu** is `brand_menu` + overrides: price overrides, item availability flags, section ordering, local additions, local removals.
- **Never copy the full menu per location** as a separate editable document — 4,000 copies drift. Store overrides keyed by `(location_id, item_id)` and compose at read time (or at publish time into a materialised snapshot; say which).
- **Versioned menus**: every publish is immutable (`menu_version`), and a location points at the version it is serving. Rollback is a pointer change. This also makes "what did the menu look like on Tuesday" answerable for disputes.

## 3. Rendering is the hot path
- Read traffic is 100x write traffic and bunched at meal times. **Pre-compose the resolved menu per (location, channel) at publish time** and store it as one JSON document; the QR request is a single cache lookup.
- Serve from a **CDN with the version in the URL** (`/m/loc-4412/v87`). A publish changes the pointer, which changes the URL, which busts the cache with no purge calls.
- **Availability is the exception**: it changes too fast to re-publish a whole menu. Keep a tiny `sold_out(location_id, item_id, until)` set, fetched separately (or a shared Redis), and have the client grey out items. Target freshness: seconds to a minute, not instant.

## 4. Time-of-day and channel rules
- Schedules are rows: `(menu_version, days, start_local_time, end_local_time)` — breakfast/lunch/dinner, plus "happy hour applies only at the bar".
- Evaluate schedules in the **location's local time zone**, and handle the midnight-wrapping one (a 22:00–02:00 late menu).
- **Channel** selects the price book and hides items flagged not-for-delivery (melty things). Third-party delivery marketplaces get their own markup price book.

## 5. Writes and the admin side
- Admin edits are **drafts** on a branch of the menu; publish is atomic across all locations or scoped to a region.
- **Pricing audits**: a price change is a row with who/when/old/new; chains get audited on this.
- Photos and translations live in object storage keyed by item id + locale; a missing translation falls back to the brand language rather than showing blank.

## 6. Failure and edge cases
- **CDN down**: origin serves the same versioned JSON; it's static enough to survive.
- **Availability store down**: show the menu without sold-out flags rather than failing — and say why that's the right failure direction.
- **Item removed mid-order**: order lines snapshot name and price at add-to-cart so a later menu change never rewrites what someone is paying.
- **Allergen changes** must propagate immediately: allergen fields are safety-critical, so treat an allergen edit as a forced re-publish, not a next-batch change.

## 7. What separates a strong answer
One brand master plus per-location overrides instead of 4,000 copies, immutable menu versions behind a pointer so rollback and CDN cache-busting are the same mechanism, availability split out as a small fast-changing set because it is a different data lifecycle, and channel/time-zone rules modelled as data rather than code.
