# Design a payment system: a system design interview breakdown

A payment question checks whether you understand money as data that must never be created or lost. Every other system design topic lets you hand-wave a lost message; here you cannot. The interview is about idempotency, the ledger and what happens when the network drops between the charge and the confirmation.

## 1. Requirements

**Functional**
- Charge a customer with a card, return a payment id with a status.
- Refund a payment, fully or partly.
- Support async methods (bank transfer, wallets) that settle hours later.
- Give the merchant a way to query a payment by idempotency key.

**Non-functional**
- The card is charged **exactly once** from the customer's point of view, even if the client retries.
- Writes are durable before you return success: 99.99%+ availability on the read path, strong consistency on a single payment's state.
- Throughput assumption to say out loud: 5,000 payments/second peak, ~100 bytes each, so ~500 KB/s of payment rows - small data, hard consistency.

## 2. API

```
POST /payments   Idempotency-Key: <uuid>
{ amount_minor: 4999, currency: "USD", card_token: "tok_...", merchant_id: "..." }
-> 201 { id, status: "authorized" | "pending" | "failed" }

POST /payments/{id}/refunds   Idempotency-Key: <uuid>
{ amount_minor: 1000 }
-> 201 { refund_id, status }
```

The `Idempotency-Key` is client-generated and required. Server stores `(merchant_id, key) -> response` for 24 hours. Same key with the same body returns the stored response; same key with a different body returns 409 - that detail alone separates a senior answer from a junior one.

## 3. Data model

- `payments(id, merchant_id, amount_minor, currency, status, idempotency_key, created_at)`
- `payment_attempts(id, payment_id, psp, psp_reference, status, raw_response)`
- `ledger_entries(id, account_id, payment_id, direction, amount_minor, created_at)` - append-only.

Money is stored as **integers in minor units**. Never floats. The ledger is append-only and the balance is a sum; a refund is a new entry pointing at the original payment, not an update.

## 4. The core problem: double charges

The client sends `POST /payments`, the PSP authorises, and then the response is lost. The client times out and retries. Two ways to get it wrong:

1. You create a second payment row and charge the card again.
2. You return the first row but its status is still `pending` and the merchant retries the refund.

The fix is a state machine with an idempotency key in the `UNIQUE` index, and one rule: **the payment row is created in `pending` before you call the PSP**, carrying the idempotency key through to the PSP call so the PSP dedupes too (Stripe-style `Idempotency-Key` header on their side). A unique violation on insert means another request won the race: read that row and return it.

```
pending -> authorized -> captured -> refunded (partially | fully)
   |            |
   +-> failed   +-> voided
```

Transitions are guarded (`UPDATE payments SET status='authorized' WHERE id=? AND status='pending'`) so a stale webhook cannot move a payment backwards.

## 5. Webhooks and reconciliation

PSP calls back with the final state. Webhooks arrive **out of order and more than once**, so:

- Verify the signature, then look the payment up by PSP reference.
- Apply the state machine guard; a duplicate webhook is a no-op.
- Never trust the webhook body's amount without comparing to your own row.

Any payment still `pending` after N minutes goes to a reconciliation job that queries the PSP by idempotency key and settles it. Say this explicitly: reconciliation is the safety net that makes "exactly once" survivable.

## 6. Trade-offs to raise yourself

- **Single database vs sharded**: payments start on one strongly consistent store; shard by merchant_id when write volume forces it. Cross-shard transfers need a saga or a ledger with a settle step.
- **Sync vs async capture**: authorise synchronously (the customer is waiting), capture asynchronously for delayed settlement.
- **Outbox pattern**: write the ledger entry and the event to an `outbox` table in the same transaction; a relay publishes it. No dual-write, no lost events.

## 7. Follow-ups you should expect

- "What if the PSP is down?" - fail fast with a 503 and a clear `retry_after`; the idempotency key makes the client's retry safe.
- "How do you refund partially twice?" - cap refunded amount at the original with a conditional update inside one transaction.
- "How do you report balances?" - sum the ledger by account, or keep a materialised balance updated in the same transaction; state which and why.

Practice saying the state machine, the idempotency key and the reconciliation job in that order - they are the three things the interviewer is listening for.

More free, worked interview questions and answers: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-33)
