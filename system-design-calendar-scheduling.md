# Design a meeting scheduling service: the system design interview breakdown

**The prompt:** "Design a service like Calendly. A host publishes availability; a guest picks a slot and gets a calendar invite. Two guests must never get the same slot."

The shape is **availability computed from calendars plus exceptions, a slot held long enough to book, and a single authority per host that decides who wins**.

## 1. Clarify in one breath
- Hosts connect a calendar (Google/Outlook/CalDAV) and set rules: working hours in a timezone, meeting types (30/60 min), buffers, notice period, max per day.
- Guests are anonymous (no account), see a link per meeting type, pick a slot in their own timezone.
- Correctness: no double-booking of a host; a calendar event exists in both calendars after booking; the host's existing events on their calendar block slots.
- Scale: many hosts, moderate QPS; the hard part is read-your-own-writes with external calendars and timezones/DST.

## 2. Availability: stored rules minus live busy times
- **Rules** are stored per host and meeting type: weekly hours, timezone (IANA id, never a UTC offset, because DST shifts), date overrides (holidays, "this Friday off"), buffers before/after, minimum notice, booking window (e.g. next 30 days).
- **Busy times** come from the host's connected calendars, synced by push notifications (webhook/change token) with a periodic full re-sync as a backstop. Cache the next 60 days of busy intervals in the service, keyed by host; if the sync is stale, the UI says "availability may be out of date" rather than inventing slots.
- Compute slots on read: expand each day in the host's timezone, subtract busy intervals, apply buffers and notice. Do not precompute every slot for every host - the rules are small, the expansion is cheap, and it is always correct after a rule change.
- Timezone edge cases: a guest in a timezone with a half-hour offset, DST change inside the booking window, a host who changes timezone. Store everything in UTC instants and show local time from the IANA zone.

## 3. Booking: hold, then confirm
- The guest picks a slot; the service **reserves** it: an insert into `bookings(host_id, start_utc, end_utc)` with a unique constraint on the host's time. Postgres exclusion constraint `EXCLUDE USING gist (host_id WITH =, tstzrange(start, end) WITH &&)` is the clean answer: the database itself refuses overlapping rows, even for a one-man race.
- On top of that, a short **hold** (TTL 10 minutes in Redis or a `status=pending` row) while the guest fills in their name and email; a cron/sweeper expires pending holds.
- Confirm flips the row to `confirmed` and writes events to both calendars through an **outbox**: the API call returns once the DB row is confirmed; calendar writes are retried by a worker with idempotency keys (the provider's event id stored on the booking). If the host's calendar write fails after retries, the booking stays confirmed and the host is emailed a .ics - the booking of a slot must not depend on a third-party API being up.
- Cancel/reschedule: a signed link with a token per booking; cancelling releases the slot and deletes the calendar events idempotently.

## 4. Third-party calendars are the flaky part
- Sync: subscribe to push notifications for each connected calendar; on push, fetch incremental changes (Google syncToken / Graph delta). Store busy intervals, not event details; respect privacy - only `transparency`-style free/busy is needed.
- Rate limits and token expiry: refresh tokens in a job before expiry; back off on 429; a host with a broken connection shows a banner and is treated as "all time busy" for scheduling or as rule-only, but say which.
- Re-sync races: a slot booked 2 seconds ago may not yet appear in the synced busy cache. The booking DB is the source of truth for our own bookings; always subtract confirmed bookings from availability in addition to synced busy times.

## 5. Follow-ups you should expect
- *"Two guests click the same slot at the same millisecond."* Unique/exclusion constraint or a conditional Redis lock on `(host, start)`; one insert wins, the other gets a 409 and fresh availability. Never read-check-then-insert without a constraint.
- *"Host accepts manual approval."* Booking goes to `pending_approval` and holds the slot for a configurable window (e.g. 24h); auto-decline or expiry frees it.
- *"Round-robin across a team."* Each booking is assigned to one member; the constraint is per member, and the assignment happens inside the same transaction as the insert (pick least-loaded free member, then insert).
- *"Reminders."* A scheduler keyed on booking id fires at T-24h and T-1h; idempotent send so a retried job doesn't double-email.
- *"What is hardest here?"* Timezones and external calendar sync, not scale. Say that; it shows judgement about what actually breaks.

## 6. What good sounds like
"Availability is computed on read: stored rules in the host's IANA timezone minus synced busy intervals and our own confirmed bookings. A booking is an insert with a database exclusion constraint on the host's time range, with a short pending hold while the guest fills the form. Confirmation writes to external calendars through an outbox with idempotency keys, so a slow Google API never blocks the slot; cancels release it idempotently."
