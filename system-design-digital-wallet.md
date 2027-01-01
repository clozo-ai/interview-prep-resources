# Design a digital wallet: the system design interview breakdown

**The prompt:** "Design a wallet for a payments app: users top up, send money to each other, and withdraw. The balance must never be wrong."

The trap is `UPDATE users SET balance = balance - 100`. The interviewer wants a **double-entry ledger**, **idempotency**, and **transfers across two rows**.

## 1. Clarify in one breath
- Balances in minor units, integers only.
- Transfers are between two wallets in one system, so they can be one atomic transaction.
- Where is the real money? A partner bank or PSP holds it; the wallet is an internal ledger. Reconciliation runs daily.
- Consistency: read-your-writes for the sender is needed; the receiver can see it a moment later.

## 2. The ledger
- **Append-only entries**, never updates: each transfer writes at least two rows (debit sender, credit receiver) with the same transfer id, and the invariant is that entries per transfer sum to zero.
- **Balance**: either the sum of entries for the account, or a cached balance updated in the same DB transaction with a version column. At scale, a wallet row with balance and version, updated under optimistic concurrency (`WHERE version = ?`), while entries remain the audit trail.
- **Idempotency**: the client sends an idempotency key; the API stores (key, request hash, response) for 24h and returns the stored response on replay. A retried transfer must never debit twice.

## 3. The transfer path
1. Client calls `POST /transfers` with from, to, amount and idempotency key.
2. In one DB transaction: insert the transfer row (status pending), insert two ledger entries, update both balances with version checks. Deadlock risk: always lock accounts in id order.
3. Commit, return the transfer id; a worker notifies the receiver through the push/notification service.
4. Insufficient funds: reject before writing, with the balance snapshot in the error.

## 4. What they push on
- **"Same wallet sending two transfers at once."** The optimistic version check makes one fail with a conflict; the client retries with the same idempotency key.
- **"Top-up from a card."** The external leg can fail after you credited, so model it in two steps: a pending top-up credits nothing until the PSP webhook confirms; only then post the ledger entries. The webhook handler is idempotent on the PSP's event id.
- **"How do you know the ledger is right?"** Daily reconciliation: sum of ledger entries per wallet equals the cached balance, and the sum of all wallets equals the PSP settlement total. Any difference pages someone with the transfer ids.
- **"Withdrawals."** A withdrawal holds funds (a held entry) until the bank confirms; on failure the hold is released with a compensating entry, never by editing history.

## The answer that lands
An append-only double-entry ledger in integer minor units, balances updated under optimistic concurrency in the same transaction, idempotency keys on every money-moving call, holds for external legs, and a daily reconciliation against the bank.
