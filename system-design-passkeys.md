# Design passkey (WebAuthn) authentication: the system design interview breakdown

**The prompt:** "A consumer app with 30 million accounts is moving from passwords to passkeys. Users must be able to sign in on a new device, recover when they lose a phone, and keep their account if the phone is gone. Design it."

The interview is about **public-key credentials as rows**, **the challenge as a short-lived server object**, and **recovery without a password**.

## 1. Clarify in one breath
- A **passkey** is a key pair on the user's device; the server stores only the **public key**, a credential id, and a signature counter.
- Login is two requests: an options request (server sends a random challenge and the allowed credential ids) and a verification request (the device signs the challenge).
- A user can register several passkeys (phone, laptop, security key) and a passkey syncs across devices through the platform's keychain.
- Recovery matters more than login: losing a device must not mean losing the account.

## 2. The credential is a row, the challenge is a cache entry
- `credential(credential_id PK, user_id, public_key, sign_count, aaguid, transports, created_at, last_used_at, name)`.
- The challenge is a random 32-byte value stored server-side with a TTL (e.g. 5 minutes) keyed by a `challenge_id` that is also set as a cookie or returned to the client. It is single-use: delete on verify, and a replay fails because the challenge is gone.
- Verification checks, in order: challenge matches and is unexpired, `rpId` and origin match the expected host, the client data type is `webauthn.get`, the signature verifies over `authenticatorData || sha256(clientDataJSON)` against the stored public key, and `sign_count` is not regressing (a counter of 0 means "not supported", not a failure).

## 3. Login without an identifier is a different flow
- With a username, the server can return the allow-list of credential ids for that user. Without one ("passkey-first" login), the device offers a credential and the server looks it up by `credential_id` - so the credential id must be discoverable, which is exactly what the platform picker does.
- The discoverable flow means the login page has a single button: "Sign in with a passkey". The server starts with an empty allow-list, verifies whatever comes back by id.
- The username-first flow still exists for shared devices; same verification, different options endpoint.

## 4. Registration and upgrading existing users
- Adding a passkey requires an authenticated session (a "silent" registration when the user is already signed in), so you never register a passkey to an unverified identity.
- A password can stay as a fallback for a transition period, but the account should show "add a passkey" at every login until it has two.
- A passkey can also be registered during a password reset - that is the easiest moment to convert a user.

## 5. Recovery is the hard part - design it explicitly
- Two passkeys on two devices is the primary defence: prompt for a second one after the first.
- When only one exists and it is lost: a recovery flow with a **separate factor** (email link with a short TTL plus, for sensitive accounts, a one-time recovery code issued at enrolment and stored hashed).
- Recovery codes are single-use rows `(user_id, code_hash, used_at)`; verify consumes one in a conditional update. The email link is a signed token with a nonce stored server-side and deleted on use.
- After any recovery, a notification goes to every registered channel and all other sessions are revoked - the same rule as a password reset.

## 6. Sessions after login
- A successful assertion issues the normal session (opaque token or signed cookie) - passkeys replace the *authentication* step, not the session layer.
- Passkey login is phishing-resistant because the origin is bound into the signed data; log the `aaguid` and transports so support can tell a platform passkey from a hardware key.

## 7. Edge cases
- **Synced passkeys** (iCloud, Google) can appear on a new device without re-registration; the credential id stays the same and the signature counter may not increase - do not treat a flat counter as a clone.
- **Credential id collisions**: a credential id is scoped per rpId; keep `user_id` out of the lookup key and never trust a client-supplied handle.
- **Account enumeration**: an options request for an unknown username should still return options without revealing whether the user exists.
- **Clock and attestation**: attestation is optional; skipping it removes a whole class of compatibility bugs at the cost of not knowing the authenticator model.

## 8. What the interviewer is listening for
- "The server stores public key, credential id and counter; the challenge is a single-use, short-TTL server object."
- "Discoverable credentials make passkey-first login a single button."
- "Two passkeys plus hashed one-time recovery codes, and recovery revokes other sessions."
- "Synced passkeys may not increment the counter - a flat counter is not an attack."
