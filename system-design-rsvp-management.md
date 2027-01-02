# Design an RSVP and guest list service: the system design interview breakdown

**The prompt:** "People create an event (wedding, birthday, conference side party), invite guests by link, SMS or email, and track who is coming, with plus-ones and meal choices. Design it."

The interview is about **an invitation token that is both a public link and a per-guest identity, a headcount that has to be right for a caterer, and edits that arrive until the last day**.

## 1. Clarify in one breath
- Actors: host (creates event, invites, edits), guest (opens link, RSVPs, adds plus-ones, picks a meal), co-host (helps manage), the venue/caterer (needs a final headcount).
- Objects: `event` (host, date, venue, guest_limit, rsvp_deadline), `invite` (event, guest name/contact, token, channel, status), `response` (invite, attending, party size, meal choices, notes, updated_at, version), `guest party member`.
- Targets: RSVP page opens fast on a phone from a link; one link per guest (or one shared link with name lookup); host sees live counts; final headcount exportable at the deadline; no guest can RSVP for someone else's invite.

## 2. Invitation tokens, not just a shared URL
- Each invite gets a random high-entropy token used in the link (`/r/{token}`). The token identifies the invite (and therefore the party); it is not guessable and it is stable so a reminder SMS reuses it.
- For "open" events, a shared link plus a name/email step works, but for seated dinners the per-guest token is what makes one RSVP per household enforceable. The host can also add guests manually.
- A token is revocable: removing an invite sets it inactive, and the page says "this invitation is no longer valid". Do not delete rows - responses from removed invites remain in history for the host.

## 3. RSVP is an upsert with a version
- A response is keyed by invite id, with attending (yes/no/maybe), party size (1 + plus-ones up to the invite's allowance), meal choices per attending member, and notes. Submitting again updates it - guests change their minds three times and the host sees the latest.
- Use optimistic versioning: the page carries the version it loaded; a stale submit gets a conflict and the page refreshes. That stops two devices of the same household overwriting each other silently.
- Changing attending to "no" clears meal choices and releases the seats; the headcount is derived from responses, never stored as a lone counter that can drift.

## 4. Live counts that a caterer can trust
- The host dashboard reads `SELECT attending, count(*) ...` from responses (indexed by event), with the party size. A materialized count updated on every response change is fine for large events, reconciled with a recount.
- Deadline behaviour: after the RSVP deadline, the page becomes read-only unless the host reopens it; the final headcount snapshot is stored with a timestamp so "what did we tell the caterer on Tuesday" is answerable.
- Export (CSV) per event with dietary restrictions aggregated, because the caterer needs "12 vegetarian, 3 gluten-free", not a list of names.

## 5. Reminders and delivery channels
- Reminders go out per invite on a schedule (save-the-date, invite, reminder at T-7 days, final at the deadline) and only to invites without a response. Each send is recorded per (invite, step) so a retry never double-texts.
- Channels: email with the token link, SMS with a short link, and a QR code on a printed card for older guests. Delivery is best-effort; bounced emails show on the host's list so they can call.
- Invites are rate limited per event and per sender domain to protect reputation, and the email content is plain so it does not land in spam.

## 6. Edge cases that make or break the product
- Plus-ones: allowance per invite, names optional until RSVP, and children counted separately if the event allows. Party size is capped server-side, not in the UI only.
- Duplicates: the same person invited twice (by email and by SMS) merges into one invite with two channels, or stays separate with a warning on the host list.
- Privacy: the guest page shows only the guest's own invite, never the whole guest list (unless the host publishes one); tokens appear in URLs, so no PII in the URL itself and no token in referrer headers to third parties.
- Offline/failed submit: the form retries idempotently on the invite id and version.

## 7. What the interview is really checking
- Per-invite high-entropy token as identity, revocable, reusable across reminder channels.
- Response upsert with optimistic versioning, party size and meal choices per member, headcount derived from responses.
- Deadline snapshot and an aggregated dietary export for the venue.
- Reminder schedule recorded per (invite, step), bounce visibility, rate limits.
- Privacy details: no PII in tokens, guest page scoped to own invite.

**Trade-offs to name:** per-guest tokens (one RSVP per household, more rows) vs a single shared link (easy to share, anonymous responses harder to reconcile); live derived counts (always correct, a query per dashboard view) vs materialized counter (fast, drift risk); email+token (works everywhere) vs SMS short links (higher open rate, cost and shortcodes); merge duplicate invites automatically (clean list) vs flag for host (safe, manual work).

## 8. Follow-up that separates candidates
"A guest forwards their link to a friend who RSVPs 'yes with a plus-one' that the host never invited." Answer: the token identifies the original invite, so the response updates that invite's party size; the server enforces the invite's plus-one allowance (a forwarded link cannot add more than allowed), the host list shows the new party size next to the original guest name, and a note tells the host the response came from a different device than the invite's contact - so they can call and confirm.

## 9. The 60-second summary
Every guest has an invite with a high-entropy token that is the identity of the RSVP page; responses are upserts keyed by invite with optimistic versioning, party size and meal choices per member; counts are derived from responses, a deadline snapshot is stored for the venue, and dietary needs are exported aggregated; reminders are recorded per (invite, step) and sent over email/SMS/QR; tokens are revocable and the guest page is scoped to one invite with no PII in the URL.
