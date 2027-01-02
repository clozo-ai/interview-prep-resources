# Design a chargeback and dispute management system: the system design interview breakdown

**The prompt:** "Customers dispute card charges with their bank. You receive the dispute, gather evidence, submit it before a deadline, and track the outcome. Thousands a month, many lost because evidence is late. Design it."

The interview is about **a strict-deadline workflow per dispute, evidence assembly from many sources, and never missing a submission window**.

## 1. Clarify in one breath
- Actors: customer (contacted the bank), bank/network (sends disputes via the payment processor), the merchant's dispute team (reviews, submits evidence), the processor API (receives evidence, reports outcomes), finance (liability accounting).
- Objects: `transaction` (payment intent, amount, method, card, 3DS flag, merchant), `dispute` (transaction, network reason code, amount, stage: first chargeback / pre-arbitration, deadline, status), `evidence bundle` (documents, delivery proof, IP, device, customer contact, refund status), `submission` (bundle, submitted_at, processor reference), `liability entry`.
- Targets: no dispute misses its deadline; evidence assembled automatically from order/delivery/comm logs; a re-disputed or pre-arbitrated case retains the previous bundle; every state change is auditable.

## 2. Dispute intake is an event from the processor
- Disputes arrive as webhooks (with occasional duplicates and out-of-order events) and sometimes only in a daily report. Ingest idempotently on the processor's dispute id, store the raw payload, and map the network reason code to an internal category (fraud, product not received, not as described, duplicate, cancelled recurring).
- The reason code drives the playbook: what evidence is required and how strong each piece is. Keep the mapping data-driven; networks add codes and change them.
- The deadline is the single most important field: computed from the dispute date plus the network's window (often 7-20 days) and stored as an absolute time in UTC. A scheduler watches for disputes with no submission nearing the deadline and escalates - this is the failure the product exists to prevent.

## 3. Evidence assembly from the sources you already have
- The order system knows what was bought and when; the fulfilment system knows the tracking number and delivery confirmation; the session store knows the IP, device and checkout time; the support tool knows the customer chat. An assembler job pulls what exists by transaction id and builds a bundle with a checklist per reason code.
- Strong evidence for "product not received": proof of delivery (carrier scan, signature, GPS drop) beats a screenshot of the tracking page; for "unauthorised", 3DS proof and prior order history from the same device; for "not as described", photos and the listed description as shown at purchase.
- The bundle is a snapshot: files (PDFs, images) in object storage, manifest JSON in the dispute record, hashes recorded. The merchant can edit before submission; the submitted version is immutable and re-used if the case escalates.

## 4. Submission with idempotency and confirmation
- Submitting sends the bundle to the processor's API (or uploads files then references them). Each submission attempt is a row with an idempotency key so a retry cannot create two submissions; the processor's response is stored with the raw body.
- If the API is unavailable close to the deadline, retry with backoff and escalate to a human queue when a threshold is passed - and if supported, a fallback path (upload in the processor's portal, recorded manually).
- Acceptance does not mean won: the outcome arrives later by webhook or report (`won`, `lost`, `partial`), and the dispute closes with the evidence linked.

## 5. Accounting, liability and the ledger
- A dispute creates a liability entry (provisional debit) for the amount when opened; an outcome updates it (`won` releases, `lost` makes it final, `partial` adjusts the difference). Fees (chargeback fee, representment fee) are separate entries referencing the same dispute.
- The ledger is append-only rows tied to transaction and dispute ids; finance reconciles against processor settlement reports. A duplicate webhook never creates a second liability row (idempotent on dispute id + event type).
- Refund race: if a refund is issued while a dispute is open, that is a strong piece of evidence ("already refunded"), but you must not double-refund - check dispute state before processing refunds on that transaction.

## 6. Analytics that change behaviour
- Track win rate by reason code, by evidence type included, by product, by amount bucket. That tells the merchant which evidence actually wins and which product category is losing.
- Track operational metrics: disputes unassigned for >24h, disputes submitted in the last 24h before deadline, auto-assembled vs manual. Alert on them.
- Expose a per-transaction timeline for support: what the customer bought, what was delivered, what was submitted, what the network decided. Support answering "what happened with my dispute" with a full timeline is the difference between a repeat contact and a resolved one.

## 7. What the interview is really checking
- Idempotent intake on the processor's dispute id, reason-code driven playbooks stored as data.
- Deadline as an absolute time with an escalation scheduler - the no-missed-deadline guarantee.
- Evidence assembly from order, fulfilment, session and support systems; immutable submitted snapshot; hashing.
- Idempotent submission with retries and a manual fallback.
- Append-only liability ledger with fee separation and duplicate-proof events; refund-race check.

**Trade-offs to name:** auto-submit when complete (fast) vs human review (better judgment, slower); store evidence bundles durably for years (audit, storage) vs regenerate on demand (cheap, sources may change); auto-represent a lost first chargeback (recover more, fees and time) vs accept (avoid costs); webhook-only intake (fast) vs daily report reconciliation (safety net for missed events).

## 8. Follow-up that separates candidates
"The processor's API is down for two hours on the day 40 disputes hit their evidence deadline." Answer: each submission is attempted with its idempotency key on a backoff schedule; a watchdog sees the queue of disputes within 24h of deadline with no submission and pages the dispute team; the team falls back to uploading through the processor's portal and records the reference manually on the dispute; when the API returns, the retry checks whether a submission already exists (by key or by manual reference) so nothing is submitted twice, and any dispute that missed its window is flagged for finance with the liability outcome.

## 9. The 60-second summary
Disputes are ingested idempotently from processor webhooks or reports with a reason-code playbook and an absolute deadline watched by an escalation scheduler; evidence is assembled automatically from order, delivery, session and support data into a hashed, immutable submitted bundle; submission is idempotent with retries and a manual fallback; outcomes update an append-only liability ledger with fees separate; and analytics by reason code and evidence type feed back into which evidence gets collected first.
