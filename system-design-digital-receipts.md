# Design a digital receipts platform: the system design interview breakdown

**The prompt:** "A retail group emails digital receipts for 40 million purchases a month across 3,000 stores. Each receipt is a PDF, is searchable by the customer, feeds expense claims and returns, and is kept for seven years. Design it."

The interview is about **write-once documents**, **long retention with cheap storage**, and **a lookup key the customer actually has (their email)**.

## 1. Clarify in one breath
- A **receipt** is an immutable document created from a point-of-sale transaction: header, line items, tax, payment, store, barcode.
- The customer is identified by email or loyalty number; a receipt is delivered by a short link in an email, and also lives in an account if they have one.
- Returns check a receipt by its barcode/id. Expense tools query by date range.
- Retention is seven years; the receipt must be retrievable and provably unchanged.

## 2. The document is written once; the index can be rebuilt
- On creation, the canonical receipt JSON is stored in object storage at a content-addressed key (`sha256(receipt_json)`), and a row in the `receipt` table holds the key, the hash, `created_at`, store, total, and customer identifiers.
- The PDF is rendered once asynchronously and stored next to it. Rendering is a queue job, so a slow PDF never slows the till.
- Because the object is content-addressed and immutable, a re-render after a template bug produces a new version with a `previous_hash` pointer; the original is never overwritten - that is the whole audit story.

## 3. Lookup keys: email, barcode, store+timestamp
- The primary access path is the customer: `(customer_email_hash, created_at DESC)`. Emails are stored as a hash plus a masked form for display; searching by raw email is normalised (lowercase, gmail dot-stripping) before hashing.
- The store sends `(store_id, pos_txn_id)`, unique per store, which is the idempotency key: a POS retry does not create a second receipt.
- The barcode on the paper receipt encodes `receipt_id` plus a check digit; the return flow reads it and asks the returns service, not a wildcard search.

## 4. Delivery is a link, not an attachment
- The email carries a short link to a signed URL with a long expiry and a per-receipt token. The link is what is re-sent, so "resend my receipt" costs one email and no regeneration.
- A link token is scoped to one receipt and revocable; a receipt shared with an expense tool is shared as a token with a TTL, not as a public URL.

## 5. Retention is a tiering problem
- Hot (0-90 days): the same store as the index, fast, on SSD-backed object storage.
- Warm (90 days - 2 years): moved to infrequent-access storage; the key in the row is updated with a status flag by a lifecycle job, not moved in the read path.
- Cold (2-7 years): archive storage with a retrieval promise of "within an hour"; a customer asking for an old receipt gets it by email after the retrieval, and the UI says so.
- Seven years is a retention floor, not a delete-at date: deletion is a separate job that only runs after the term and the legal hold check.

## 6. Search without a search engine on the document
- Full-text over receipt bodies is not the product; structured filters are: date range, store, total range, card last-4. A composite index on `(customer_id, created_at)` plus a narrow column table covers it.
- Line items live in a child table per receipt (or inside the JSON, extracted at write time) so "what did I buy" is a detail fetch, not a full scan.

## 7. Edge cases
- **Split payments** and **partial refunds** are children of the receipt, with their own rows and a running balance; the document itself stays immutable and shows them as annotations when re-rendered.
- **Fraud check** at create: a receipt for a store that did not exist at that timestamp is rejected; duplicates by hash are logged for the store, not silently dropped.
- **Data residency** - one region's receipts stay in that region's bucket; the index carries the region and routes reads.

## 8. What the interviewer is listening for
- "Content-addressed immutable objects plus a small index; PDFs rendered asynchronously and versioned by hash."
- "The POS transaction id is the idempotency key."
- "Delivery is a scoped, revocable token link, not an attachment."
- "Retention is lifecycle tiering with a background move, and deletion is a separate guarded job."
