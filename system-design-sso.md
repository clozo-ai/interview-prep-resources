# Design single sign-on (SSO) for a B2B product: the system design interview breakdown

**The prompt:** "A company buys your product and wants its employees to log in with their existing identity provider — Okta, Azure AD, Google Workspace. One employee leaves, and they must lose access everywhere immediately. Design it."

The interview is about **trust between organisations**, **what you store and what you never see**, and **how a logout or removal propagates**.

## 1. Clarify in one breath
- Your product is the **service provider (SP) / relying party**; the customer's IdP is the **identity provider**.
- Two protocols people mean by SSO: **SAML 2.0** (XML assertions, enterprise default) and **OIDC** (OAuth2-based, JSON id_token, modern default). Pick one to describe and say you support both.
- Each customer tenant configures its own IdP connection — this is per-tenant configuration, not per-user.
- The requirement that matters: **deprovisioning**. When IT disables the account, access ends.

## 2. Per-tenant connection config
- `sso_connections(tenant_id, protocol, idp_entity_id, sso_url, certificate(s), attribute_mapping, status)`.
- **Certificate rotation** is a real production feature: store a list of certs, accept any in the list, and let tenants add the new one before removing the old. Expired-cert outages are the classic SSO incident.
- Attribute mapping: which IdP claim is the email, name, groups. Validate at save time with a test login so misconfiguration is caught inside the admin UI, not at first login.
- Identifier: **email is not a stable id** (people change names). Prefer the IdP's immutable subject (`NameID` / OIDC `sub`) scoped to the connection, and store `(connection_id, subject) → user`.

## 3. The login flow, in the words you would say aloud
- **SP-initiated (SAML)**: user hits `app.com/login?tenant=x` → we redirect to the tenant's IdP with an AuthnRequest, a RelayState, and a request id → IdP authenticates the user and posts a signed SAMLResponse to our ACS endpoint → we verify: signature against the tenant cert, issuer matches, audience is us, `NotBefore`/`NotOnOrAfter` valid, request id matches (replay protection) → we create the session.
- **OIDC**: redirect to the authorization endpoint with client_id, redirect_uri, state, nonce, scope=openid → IdP redirects back with a code → **the code is exchanged server-to-server** for tokens over TLS → we verify the id_token signature (JWKS by `kid`), `iss`, `aud`, `nonce`, `exp` → session.
- **IdP-initiated** (user clicks the tile in Okta): no request id to match — this is where **replay attacks** live, so validate assertion ids against a seen-cache for the validity window, or disable IdP-initiated and say so.
- **Signed assertion vs encrypted**: verify the signature first, never read claims before verifying. Reject `alg: none` in OIDC.

## 4. Sessions and the logout that actually works
- Your app sessions are **your own** (a cookie → session in your store). The IdP assertion is exchanged once and never trusted again for that session.
- **Single Logout** is the hard part: when the IdP sends a LogoutRequest (or the admin clicks "sign out everywhere"), back-channel it to your app and kill the sessions. Keep a `user_sessions` index by user so logout is "delete these", not a scan.
- **Deprovisioning without SLO**: most customers never wire Logout. So (a) **session lifetimes are short** (hours, not months) with silent re-auth via the IdP where possible, and (b) **SCIM** provisioning pushes user deactivation to you directly — deactivate = revoke sessions now.
- **SCIM** is the answer to "how does the leaver lose access": the IdP pushes create/update/deactivate; you keep a `provisioned_users` record and flip `active=false`, kill sessions, and block login. Name SCIM explicitly — it is the systems half of an SSO question most people forget.
- Just-in-time provisioning: on first assertion, create the user from claims, mapped to roles. Provisioned-not-yet-logged-in users exist too.

## 5. Enforcement and edge cases
- **Enforce SSO per tenant**: once enforced, password login is disabled for that domain — but keep one break-glass admin path (a tenant owner with a recovery code) or a bad cert locks the customer out.
- **Domain capture**: prove ownership of the email domain (DNS TXT record) before enforcing, or a random tenant can claim `acme.com` and harvest logins.
- **Email verified**: only trust the assertion if the IdP says the email is verified; and handle the case where two connections claim the same email (pick by tenant).
- **Clock skew**: allow ±2-3 minutes on NotOnOrAfter; state it.
- **IdP down**: fall back to a pending-support path; don't let one IdP outage take the whole tenant's login hostage — describe the error page and retry.
- **Key rotation on our side**: sign our requests with a key that can rotate; publish metadata at a stable URL.

## 6. What separates a strong answer
Per-tenant connection config with certificate rotation as a first-class feature, identifiers scoped to connection+subject rather than email, strict validation order (signature → issuer → audience → time → replay), short app sessions plus SCIM deprovisioning as the real answer to "the leaver loses access", and the break-glass/domain-ownership guardrails that keep an enforced SSO tenant from locking itself out.
