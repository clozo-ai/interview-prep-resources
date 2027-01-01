# Design a password reset: the system design interview breakdown

**The prompt:** "A user forgets their password and clicks 'forgot password'. Design the flow — the token, the email, the expiry, and everything that can go wrong."

Small surface, lots of edge cases. The interview is about **single-use secrets**, **enumeration resistance**, **session invalidation**, and **not locking people out with rate limits that are too tight**.

## 1. Clarify in one breath
- Trigger: `POST /password/reset-request {email}` — response must be identical whether the account exists or not (no account enumeration).
- Delivery: an email with a link containing a token (or a 6-digit code for mobile).
- Use: `POST /password/reset {token, new_password}` — single use, short TTL.
- Side effects: all existing sessions should die, and the user should be notified ("your password was changed").
- Scale: modest — thousands per minute at peak; the hard part is correctness and abuse, not throughput.

## 2. The token is the whole design
- **Generate with a CSPRNG**, 256 bits, base64url. Never `md5(email + time)`.
- **Store only the hash** of the token (SHA-256) in the database, like a password: a leaked DB dump must not let someone reset accounts. Lookup by hash.
- **Single use + short TTL**: 15-60 minutes; `used_at` set on success in a conditional update (`WHERE token_hash = ? AND used_at IS NULL AND expires_at > now()`), so two parallel clicks produce one password change.
- **One active token per user**: issuing a new one invalidates the old (delete/mark previous tokens invalid) — the classic bug is ten valid links in an inbox after ten clicks.
- **Bind the token to the purpose**: a reset token must not be usable as an email-verify token or a login link.
- **Code variant (mobile)**: 6 digits, 10-minute TTL, max 5 attempts, per-code attempt counter — brute force is 10^6, so the attempt counter is mandatory.

## 3. Enumerating or not
- The request endpoint always returns 200 with "If that email exists, we sent a reset link." Do the work only when the account exists, but keep timing close (send email asynchronously either way).
- Rate limit by **IP and by email** (e.g., 3 requests per email per hour, 20 per IP per hour) to stop an attacker from using the reset endpoint as an email cannon.
- On successful reset, email the address: "Your password was changed. If this wasn't you, click here." That is the detection mechanism for a hijack.

## 4. After the reset: kill the old sessions
- A password change must invalidate all refresh tokens / sessions (bump a `token_version` or delete the session rows) because the attacker may already hold a session.
- Keep the current device logged in if the app wants to be nice: issue a fresh session in the same response, and log out everything else.
- Store password history (last 3 hashes) if the policy says "can't reuse", and check against a breached-password list (HIBP k-anonymity range API) rather than a long composition rule.

## 5. Email delivery is a dependency — treat it like one
- The token email goes through a queue with retries; a bounced email is silent failure to the user, so the UI must offer "resend" (subject to the same rate limit).
- Link domain must be the main domain, HTTPS, and the token must not leak in referrer headers: redirect `/reset?token=...` to a clean URL on load, or use a POST.
- Don't put the email address in the link (it's a hint to attackers and breaks if the user types a different case).

## 6. Failure modes to name
- **Token replay**: a bot scans the link twice — the conditional update makes the second a no-op/expired.
- **Token in an old inbox**: TTL plus single-active-token handles it.
- **User resets while logged in on another device**: token_version kills those sessions.
- **Email provider down**: queue + retry + "resend" button; the request endpoint stays 200.
- **Attacker sprays emails to enumerate**: same response, timing kept constant, rate limits by IP and email.
- **Race: two resets at the same moment**: database transaction + conditional update; the loser gets "link expired".

## 7. Follow-ups to be ready for
- *"How do you store the token?"* — SHA-256 hash of a 256-bit random value; the plaintext exists only in the email.
- *"What if the user's email is compromised?"* — Reset alone cannot save you; that is why the change notification and 2FA exist.
- *"How do you make the link expire exactly once?"* — Conditional UPDATE with `used_at IS NULL AND expires_at > now()` returning the row; if 0 rows, reject.
- *"How would you add 2FA to this flow?"* — After the reset link, require a TOTP or a second code before the password change, or require the old password plus the link if the user remembers it.
- *"What does the schema look like?"* — `password_reset(id, user_id, token_hash UNIQUE, purpose, expires_at, used_at, created_ip)`, indexed by `token_hash` and `user_id`.

## 8. What to say first
\"Request endpoint always returns the same 200 and is rate limited by IP and email. A 256-bit random token, stored as its SHA-256 hash, single active per user, 15-minute TTL. The reset endpoint consumes it with a conditional update so a replay is a no-op, updates the password, bumps the user's token_version to log out all sessions, and emails a change notification. The code variant uses 6 digits with an attempt counter and a 10-minute TTL.\"
