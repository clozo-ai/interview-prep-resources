# Design a certificate verification service: the system design interview breakdown

**The prompt:** "Universities and training providers issue diplomas and certificates. Employers scan a QR code to check a certificate is real, and graduates can share a link. Design it."

The interview is about **a small, tamper-evident public record with an issuer who is not always online, a verifier who must be able to trust the answer, and privacy of the graduate**.

## 1. Clarify in one breath
- Actors: issuer (university, course provider - issues and can revoke), holder (graduate - shares a link or QR), verifier (employer, another school - checks), the registry (our service).
- Objects: `issuer` (id, name, public key, status), `credential` (issuer, recipient name/id, programme, dates, grade class, serial, status: valid/revoked, signature), `share link` (credential, token, expiry), `verification log` (who checked, when, result - if allowed).
- Targets: verification in under a second from a QR scan; works offline for a verifier with a downloaded issuer key; revoked certificates show revoked; the holder's personal data is minimal and consent-based.

## 2. Signed credentials are the core
- A credential is a small JSON document (issuer, recipient, programme, dates, serial) signed by the issuer's key (Ed25519 or an established signature suite). The registry stores the document and the signature; the verifier can validate the signature against the issuer's public key without trusting the registry's database row.
- Include a **status list** mechanism (a signed bitmap or list of revoked serials, published periodically) so a verifier can check revocation without calling the registry for every serial. This is the bit that separates a toy from a real system: signatures prove authenticity, status lists prove "still valid".
- Serial numbers are issuer-scoped and never reused; the registry's id is a UUID-like handle, not a secret.

## 3. Publishing and QR links
- The holder gets a share link (`/verify/{token}`) where the token maps to the credential, plus a QR code pointing at the same URL. The link can show a public view (name, programme, dates, issuer) with personal details (student id, date of birth) hidden unless the holder opts in.
- Tokens are high entropy, unguessable and revocable; the token is not the credential id, so rotating a link does not change the credential. Sharing should not leak more than the chosen fields - a "selective disclosure" view is a set of fields the holder enables.
- Server-render the verification page so a QR scan on any phone shows the result without JavaScript; include the issuer's logo from the issuer record, never from the credential document (untrusted input).

## 4. Verification results and trust signals
- Four results: `valid` (signature good, not revoked, issuer active), `revoked` (signature good, serial on the status list), `unknown` (valid signature but issuer not recognised by our registry), `invalid` (signature mismatch or tampered). Each has plain language, the issuer name, the date checked and the status list date.
- The check should be doable independently: the page shows the issuer's public key fingerprint and the status list version so a technical verifier can reproduce the validation. That transparency is what makes an employer argue less and trust more.
- A verification log records time, result and (optionally) the verifier's domain, and the holder can see who checked. Keep logs free of extra PII, and respect a "no log" option for privacy-sensitive holders.

## 5. Issuers, keys and revocation
- Each issuer has one or more keys with a status (active, rotated, retired). Rotation keeps old keys published so old credentials still verify; never delete a key that signed anything still in circulation.
- Issuance is an API (batch CSV upload or signed request) with idempotency on (issuer, serial) so a retried batch does not create duplicates. Revocation is an append-only event with a reason code, and the status list is republished with a version and timestamp.
- If an issuer is slow to revoke (a fraudulent programme discovered later), the registry can mark the issuer suspended with a date range - the verification result then says "issuer suspended", which is different from "certificate revoked".

## 6. Privacy and abuse
- Minimal data: the credential carries the name and programme; the holder's contact details are optional and never public by default. Consider a hash of the student id for matching when the issuer needs it, rather than printing it.
- Anti-abuse: public verification pages are cheap but scraping can enumerate credentials. Rate limit per IP, make tokens unguessable, and allow creating a verification link only for issued credentials. Self-hosted fake pages: the QR should encode the canonical registry domain, and the page should be branded so an employer can tell the difference.
- Data retention: credentials are kept for the validity lifetime and beyond; logs are kept short. Deleting a credential on holder request is soft-delete with "not found" verification, unless the issuer requires the record.

## 7. What the interview is really checking
- Signed credential documents with issuer keys, serials, and published status lists for revocation without per-check calls.
- Share tokens as handles, server-rendered verification pages, selective fields, revocable links.
- Honest result taxonomy (valid/revoked/unknown/invalid/suspended) with dates and reproducible evidence.
- Issuer key rotation and append-only revocation; idempotent batch issuance.
- Privacy by default, rate limits against enumeration, short-lived logs.

**Trade-offs to name:** status list published (verifier checks offline, stale by the publish interval) vs live revocation API (fresh, a dependency); registry-hosted verification pages (simple, centralisation) vs signed documents anyone can verify (resilient, needs verifier tooling); rich credential data (useful matching) vs minimal data (privacy); public verification logging (accountability) vs no logs (privacy for holders).

## 8. Follow-up that separates candidates
"A university discovers a whole batch of diplomas was issued fraudulently eighteen months after the fact, and 200 of them were already used to get jobs." Answer: the issuer revokes by serial and republishes the status list (one signed document with a new version and timestamp); verification results flip to `revoked` immediately for the next check, previously shared links now show revoked with the date the status changed; old verifications remain in the log so employers can see when a check was done before the revocation, and the status list's historical versions are kept for exactly that argument.

## 9. The 60-second summary
Credentials are small signed documents from issuer keys with unique serials; a signed, timestamped status list publishes revocations so verifiers can check status without a call per certificate; holders share high-entropy tokens rendered as server-side pages with only the fields they enable; results are valid/revoked/unknown/invalid/suspended with dates and reproducible evidence; issuer keys rotate without invalidating old credentials, issuance is idempotent and revocation is append-only.
