# Design session management for a web app: the system design interview breakdown

**The prompt:** "Design how users stay logged in. Handle 20 million sessions, multiple devices, and the ability to log someone out immediately."

The word *immediately* is the question. If your answer is "stateless JWTs", the follow-up is "how do you revoke one?" and the answer is "you can't, without state". So the interview is a debate between stateless tokens and a session store, and the right answer is a hybrid you can defend.

## 1. Clarify in one breath
- 20M active sessions, ~2k logins/sec at peak, ~50k authenticated requests/sec.
- "Log out everywhere" and "an admin can revoke a user" must take effect within seconds, not after the token expires.
- Support multiple devices per user, and a "sessions" screen where the user sees them.
- Session lifetime: 30 days rolling, but step-up auth (recent login) required for sensitive actions.

## 2. The two models
- **Server-side session (opaque id)**: the cookie holds a random 256-bit id; the server looks it up in a store (Redis) to get `user_id`, device, expiry. Revocation is a delete — instant. Cost: a lookup on every request, and the store is critical.
- **Stateless token (JWT)**: the cookie/header holds a signed blob with `user_id`, `exp`, `session_id`. No lookup on the happy path. Cost: nothing carries revocation; you need a denylist or short lifetimes.
- **The hybrid that gets the offer**: JWT with a short access lifetime (5–15 min) plus a server-side refresh session. The session row is the source of truth; the access token is cacheable and short-lived, so revoking the session takes effect within one access-token lifetime, and you can force it to be instant by checking a version counter.

## 3. The core data model and flow
- `sessions` row: `session_id` (random, 128-bit), `user_id`, `device`, `created_at`, `last_seen_at`, `expires_at`, `revoked_at`, `ip`, a rolling `token_version`.
- Login: verify password/MFA → create session → set `HttpOnly; Secure; SameSite=Lax; Path=/` cookie holding either the opaque id or the signed refresh token.
- Every request: validate signature + `exp`; if the design says "check version", a single Redis read of the session's version/`revoked_at` (or an in-process cache with 5s TTL for the trade-off).
- Refresh: sliding window — each refresh issues a new token and extends `expires_at`; keep the same `session_id` so the device list stays stable.
- Logout / revoke: set `revoked_at` and bump `token_version`; "log out everywhere" = revoke all rows for the user.

## 4. The hard parts the interviewer is looking for
- **Revocation without a lookup on every request**: keep a short-lived access token and a version counter, or store the session in a store fast enough that the lookup is fine (Redis with sub-ms reads). Be explicit which trade-off you took and why.
- **Cookie security**: `HttpOnly` (JS can't read it), `Secure` (TLS only), `SameSite` (`Lax` is the usual balance; `Strict` breaks external-link login flows; `None` requires `Secure` and third-party cookie rules apply). No session id in localStorage, because XSS reads it.
- **Fixation**: always rotate the session id on login and after a privilege change.
- **CSRF**: with cookie auth, a state-changing request from another origin carries the cookie — use `SameSite` plus a per-session CSRF token or double-submit cookie.
- **Multiple devices**: one session per device, so "sign out of that laptop" is a per-row revoke, and the sessions screen is a simple list query by `user_id`.
- **Session hijack**: bind a session loosely to device/UA; a UA change can require re-auth instead of a hard reject (hard rejection logs out people on browser updates).

## 5. Scale and storage
- Redis (or a sharded session store) with TTL = `expires_at` handles 20M keys comfortably; the session is small (a few hundred bytes).
- Persist sessions to the primary DB asynchronously for audit and for "sessions" screen after a Redis flush; Redis is the fast path, the DB is the durable record.
- Hot-key risk: 50k req/sec to one Redis shard per user is fine because users are spread across keys; shard by session id.
- Cleanup: TTL expiry plus a nightly job for DB rows; no need to read expired sessions.

## 6. Failure modes worth naming
- **Session store down**: the choice is fail-open (accept signed tokens until `exp`, ignoring revocation) or fail-closed (everyone is logged out). Say which you picked — fail-open with a 15-minute token is usually the right call, and it's why the access token is short-lived.
- **Token theft**: short access lifetime limits the window; refresh token rotation detects reuse (a used refresh token presented again means theft → revoke the family).
- **Clock skew**: token `exp` and server clocks disagree; allow a small leeway and use server time for the session row.
- **Redis restart**: lose in-memory sessions → with a DB-backed row and a rolling version, users re-login at worst; with only Redis and no persistence, it's a mass logout.

## 7. Follow-ups the interviewer will ask
- *Why not just JWTs?* "Because logout has to be real: the session row is the truth, the JWT is a 15-minute cache."
- *How do you do 'remember me'?* Longer `expires_at` and refresh-token rotation, not a longer access token.
- *How do you log a user out of everything after a password change?* Bump a `user.token_version`; every session's token is checked against it.
- *MFA pending?* Store `auth_level` in the session and require a recent `last_mfa_at` for sensitive routes.

## 8. The 60-second answer
"Opaque session row in Redis with a DB copy: session id, user, device, expiry, revoked flag, token version. The cookie is HttpOnly, Secure, SameSite=Lax and holds either the id or a short-lived signed refresh token. Access tokens last 5–15 minutes so the happy path is stateless; revocation checks the session version, so logout and 'log out everywhere' are immediate and take effect at the next request. Rotate the session id on login and privilege change, use a CSRF token for cookie auth, one row per device so the sessions screen is a simple query, and rotate refresh tokens with reuse detection. If the store is down, fail open on the short token or fail closed — I'd fail open for 15 minutes. Watch fixation, hijack, and the mass-logout risk on Redis restart."
