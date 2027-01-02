# Design a domain registrar: the system design interview breakdown

**The prompt:** "Design the system behind a domain name registrar: domain search, registration, renewal and transfers. Design it."

The interview is about **a globally shared namespace with a slow, unreliable, authoritative external system behind every write**.

## 1. Clarify in one breath
- Actors: customer, the registrar app, the registry (the authoritative TLD store such as .com), the DNS zone publisher, payment provider, transfer authorisation contacts.
- Objects: `domain` (name, TLD, registry reference, state), `contact/handle` (registrant, admin, tech with verification status), `order` (register, renew, transfer, restore), `registration record` (start, expiry, auto-renew, locked status), `DNS zone` (records for the domain).
- Targets: never sell a domain twice; registry-limited throughput must not lose money; a renewal close to expiry must not lapse silently; and DNS must stay live even when the registrar is down.

## 2. The registry is slow, rate-limited and the only truth
- Every TLD has a registry with its own protocol (EPP over TCP/TLS, or a REST API) and its own rate limits. Every write to a domain (register, renew, transfer, update nameservers) is an `order` that goes through a state machine with the registry: created -> sent -> accepted / rejected / timed out.
- Timeouts are ambiguous - the registry may have accepted and the reply got lost. So orders carry a business idempotency key and you reconcile by querying the registry for the domain before retrying. Retrying a "lost reply" blindly double-registers and the customer is charged twice. This is the core of the design.
- Read your own view, but never answer availability from cache alone: check the local database first; if it says taken, trust it; if it says free, confirm against the registry before creating the order, and again inside the registry call - registrations race.

## 3. Availability, premium names and pricing
- Search is a check against the registry's availability API with its own budget. Batch and rate-limit it, cache results briefly (say 60 seconds) marked as indicative. Premium domains (short names, dictionary words) have a different price returned by the registry - show that price before the order, because the price surprises people.
- Quotes are time-boxed; the order records the quoted price and currency. If the registry price changed between quote and order, the order is rejected with a price-changed state, not silently charged at the new price.
- Every successful order embeds a payment record; a failed payment after registry registration is a debt (add credit / suspend) rather than a rollback - you cannot easily unregister.

## 4. Lifecycle: renewal, expiry, grace, redemption
- A domain's life is a sequence of dates: `expires_at`, `renew_grace_end`, `redemption_end`, `deletion`. They are registry-defined periods per TLD and are configuration, not constants.
- Renewal is an order like any other, triggered by a dated schedule (auto-renew 30 days before expiry, retry on failure, notify the customer via a list of attempts). Auto-renew with a stored payment method needs the customer to be notified and to be able to opt out - this is a frequent product requirement.
- Missed renewal walks the domain through grace (still works, can be renewed at normal price) -> redemption (restore fee, DNS may be replaced by a parking page) -> deletion. A daily job over an indexed `state, expires_at` scan moves them and emits events; it must be idempotent so a double run does not double-charge a restore.
- A domain that someone else takes after deletion is a new registration - the old one keeps its history, relations are by customer and timeline, not overwritten.

## 5. Transfers are a two-sided protocol with email
- Outgoing transfer: the gaining registrar sends a request with an authorisation code; the losing registrar notifies the registrant and can veto (client transfer prohibited, unpaid). A transfer takes up to 5 days unless approved by the registrant. The domain can change statuses over that period without the registrar receiving a single request - so reconcile the state from the registry, not from local assumptions.
- Transfer lock (`clientTransferProhibited`) is set by default after registration to stop hijacks; it must be toggled by an explicit order, and the order shows who asked and when.
- A domain can also be locked for legal disputes and expired statuses; the set of flags the registry returns is the source of "is this domain transferable" - store them as returned, versioned per reconcile.

## 6. DNS serving is decoupled
- The registrar is not the DNS server. Nameserver records live in the registry and point to DNS providers (yours or a customer's). A DNS provider failing must not break renewals. Publishing a zone change is its own order: accept into a zone store, push to authoritative servers, versioned, with a fast rollback to the previous zone.
- DNSSEC signing adds a chain: DS records go to the registry while keys stay with the DNS provider. Key rollover has to be visible as a plan (publish new key -> wait -> swap) that a system can drive and an operator can pause.

## 7. What the interview is really checking
- Every registry write is an order state machine with idempotency keys and reconciliation on ambiguous timeouts.
- Availability checked against the registry with a short cache; premium pricing quoted and guarded.
- Lifecycle dates per TLD as configuration, with a dated sweeper that is idempotent.
- Transfers modelled as a multi-day two-sided protocol reconciled from registry flags.
- DNS hosting kept separate from the registrar, because the registrar going down must not take the internet's name resolution with it.
