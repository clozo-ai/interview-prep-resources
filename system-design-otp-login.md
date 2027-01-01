# Design OTP login (one-time codes by SMS or email): the system design interview breakdown

**The prompt:** "A user types their phone number or email, receives a 6-digit code, and is logged in. Codes expire, can be retried, and must not be brute-forced. Design it."

The interview is about **a short secret that is also a rate-limit problem**, **how you store it**, and **the abuse cases** — SMS pumping and enumeration.

## 1. Clarify in one breath
- Request: user submits phone/email → you send a 6-digit code valid for 5-10 minutes.
- Verify: user submits the code → session issued, or error with attempts left.
- Resend: allowed after 30-60 s, capped per number and per IP per day.
- Constraints: SMS costs money per message and is attacked at scale; the code is only 6 digits so it must be throttled; the endpoint that sends codes is also an account-enumeration oracle.

## 2. What you store: a hashed code with attempt counters, in a fast store
- `otp_challenges(id, identifier_hash, code_hash, expires_at, attempts, max_attempts, created_at, consumed_at, channel)` in Redis with TTL, or a table if you want audit.
- **Hash the code** (HMAC with a server pepper, or bcrypt) — a database dump should not hand over live codes. Look up by challenge id or identifier hash, then compare hashes.
- **One active challenge per identifier**: requesting a new code invalidates the previous one (store the new hash under the same key and bump a version), so only the most recent SMS works. Otherwise users submit the older code and get confused, or an attacker keeps several guesses live.
- On success, `consumed_at` set atomically (GETDEL / conditional update) so the same code cannot log in twice; issue the session and delete the challenge.

## 3. The rate-limit design is the answer they want
- Per identifier: max 3 sends per hour, resend cooldown 30-60 s (store `last_sent_at`).
- Per IP: max N requests per hour; per /24 or ASN at the edge; per device fingerprint optional.
- **Verify attempts**: max 5 per challenge, then the challenge is dead and the user must request a new code. Count attempts on the challenge, not only globally — a 6-digit code with unlimited attempts is 10^6 guesses and machine-trivial.
- **Global protection**: sliding-window counters in Redis (`INCR` with TTL or a token bucket); a small delay (150-300 ms) on verify responses so guessing is slow even before rate limits hit.
- **Uniform response**: "If the number is registered, we sent a code" — never leak whether the account exists (enumeration), or make it a deliberate product choice.

## 4. SMS is a cost centre and a target
- **SMS pumping fraud**: attackers trigger many codes to premium-rate or leaked numbers, and you pay. Defence: per-number and per-IP caps, block high-cost country prefixes or require a captcha for them, a per-day budget circuit breaker, and a check that the number was seen recently for that account.
- Route through a provider with failover (two providers, health checks, per-country routing). Delivery receipts update status; a failed send frees the quota so the user can retry immediately.
- Telegram/WhatsApp/email as alternative channels where possible — cheaper and less attackable. Codes should be channel-agnostic in the data model.
- The message is short and static ("123456 is your code. Expires in 10 minutes.") — no links in OTP SMS (smishing), no branding tricks.

## 5. Security details that matter
- Code length 6 digits is fine **with** the attempt cap; 4 digits needs a tighter one. Generate with a CSPRNG (`secrets.randbelow`), never `random`.
- Bind the challenge to the identifier (and optionally the device/session cookie that requested it) — a code requested from one device should not be verifiable from another if you can help it.
- Verification endpoint is a POST, code in the body (not query string, not logged); no-store cache headers; constant-time compare.
- After success, rotate the session id (session fixation), and record the login event (IP, UA, time) for the account's security log.
- **Lockout policy**: after 5 wrong codes, a 15-minute cool-down for the identifier; do not permanently lock — that becomes a denial-of-service lever.
- Time: server-side clock only; expiry compared on the server; the client countdown is cosmetic.

## 6. Flows and edge cases
- **User requests codes 3 times quickly then uses the first**: only the last code is valid; show "we sent a new code" and a resend timer.
- **Code arrives after expiry** (SMS delayed 12 min): rejected; user requests again.
- **User changes number mid-login**: new identifier, new challenge.
- **Same number on two devices at once**: last request wins unless you key by (identifier, device). Pick one and state it.
- **Provider outage**: failover provider; if both down, fall back to email channel and tell the user.
- **Test numbers**: a small allow-list for QA with a fixed code, never enabled in production.

## 7. What separates a strong answer
Hashed codes with one active challenge per identifier, atomic consume to prevent reuse, per-identifier + per-IP + per-challenge attempt limits (a 6-digit code without them is not secure), uniform responses against enumeration, SMS-pumping defences with a cost breaker and provider failover, and an explicit note that SMS is the weakest channel and a fallback matters. That is the difference between "we store the code in Redis" and a design that survives a real attacker.
