# Design ticket transfers: the system design interview breakdown

**The prompt:** "Concert tickets are bought by one person, then transferred to another, maybe resold, maybe transferred again. Each ticket admits exactly one person at the gate. Design transfers and check-in so a ticket can never be used twice or owned by two people."

The interview is about **a scarce, movable asset**, **ownership as a ledger**, and **offline scanning at the venue**.

## 1. Clarify in one breath
- A ticket is a unique row (`ticket_id`) tied to an event, a seat, and exactly one current owner.
- Actions: transfer to a friend (free), resell (paid, platform or peer), revoke a pending transfer, check in at the gate.
- Rules: a ticket can only be transferred by its current owner, only once per transfer offer, not after check-in, maybe only up to 24 h before the event; resale may be capped at face value.
- Constraints: gate scanners have flaky Wi-Fi; 20k people arrive in 45 minutes; a screenshot of a QR code is the obvious attack.

## 2. Model: the ticket's owner is the latest entry in a ledger
- `tickets(id, event_id, seat, original_buyer_id, current_owner_id, state, version)` where state is `valid | transfer_pending | checked_in | void`.
- `ticket_transfers(id, ticket_id, from_user, to_user, price_cents, state, created_at, expires_at)` and `ticket_events(ticket_id, type, user_id, ts)` as the append-only history.
- **Ownership changes only through a conditional update**: `UPDATE tickets SET current_owner_id = :to, version = version + 1 WHERE id = :id AND version = :v AND state = 'valid'`. Two simultaneous transfers (the owner's app retries while a resale completes) therefore cannot both win — one gets 0 rows and is told the ticket moved.

## 3. Transfer states, not just "sent"
- Free transfer: `pending` (recipient must accept, expires in 24-48 h) → `accepted` (owner flips) or `expired`/`cancelled` (owner keeps it).
- While `pending`, the ticket is **locked**: it cannot also be listed for resale or transferred elsewhere. One open transfer per ticket, enforced by a partial unique index.
- Resale: `listed` → `sold` → money held in escrow → owner flip → payout to seller. The money step and the ownership step are separate; if the payout fails, the ownership has still moved and the payout is retried.
- **Recipient identity**: accept by email or handle; the accept endpoint proves who the recipient is, so the sender cannot accept on their behalf and change their mind after.

## 4. The gate: one scan, one entry
- Each ticket's QR encodes a signed token (`ticket_id, event_id, check_in_nonce, signature`) that changes when ownership changes — an old screenshot's token is invalid after a transfer. Validate signature on the scanner; no DB round-trip needed to reject a stale screenshot.
- **Online scan**: the scanner POSTs the token; the server does a conditional update `state = 'valid' -> 'checked_in'` with a `checked_in_at` timestamp; the first request wins, the second gets "already checked in at 19:42".
- **Offline scanners**: the venue's gate must keep working with no network. Load a signed snapshot of valid ticket ids + their current nonce per gate before doors open (a Bloom filter plus the hashed token list, refreshed on sync). Scans are recorded locally with a timestamp and uploaded when the connection returns; conflicts are resolved by first-scan-wins per (ticket, nonce), and a ticket that was re-scanned elsewhere raises a duplicate flag, not a denial at the door.
- **Sync edge**: a ticket transferred at 18:55 after the gate's snapshot at 18:30 carries a new nonce the gate does not know. The gate queues it as "unknown, allow if seat is free" and flags for the box office to confirm; better one flagged guest than a queue of 20k.

## 5. Failure and edge cases
- **Double accept** (recipient taps twice): idempotent by transfer id; the second call returns the same accepted state.
- **Transfer after check-in**: disallowed by the state machine; the owner sees "already used".
- **Event cancelled**: tickets move to `void`, transfers are rejected, refunds hang off the event, not the ticket.
- **Resale price caps** (e.g., face value in some jurisdictions): validated at listing time and again at sale.
- **Seat-level child tickets**: a group of four seats in one order may be transferred individually or as a block; model each seat as its own ticket row from the start.

## 6. Follow-ups to be ready for
- *"How do you prevent a ticket being sold to two people off-platform?"* — Only the platform's ownership matters: the QR nonce is per current owner, so a sold-on screenshot is dead the moment the ticket moves; the venue honours the platform state.
- *"How do the scanners scale?"* — The heavy work is stateless validation with a signature; the write is one indexed conditional update per ticket, 20k of them spread over an hour is trivial. Offline mode is what makes it hard, and that is a signed snapshot problem.
- *"How do you show ownership history?"* — The `ticket_events` ledger; the ticket row is just the latest state for fast checks.
- *"What do you test?"* — Two concurrent accepts/transfers yield one winner; a scan on two gates offline yields one entry and one duplicate flag after sync; a screenshot from before a transfer is rejected.
