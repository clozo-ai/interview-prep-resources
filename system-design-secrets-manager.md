# Design a secrets manager: the system design interview breakdown

**The prompt:** "Services need API keys, database passwords and certificates, rotated without downtime, with every read audited. 10,000 services, millions of reads a day. Design it."

The interview is about **envelope encryption and rotating the keys themselves**, **a read path that stays up when the store is slow**, and **an audit trail that is tamper-evident**.

## 1. Clarify in one breath
- A secret is a named, versioned encrypted blob with owner, rotation policy and allowed consumers.
- Reads happen at startup and on rotation; steady-state reads must be fast and available even when the control plane degrades.
- Writes (create, rotate, revoke) are rare, driven by a human or automation, and must be audited.

## 2. Envelope encryption, two layers
- Each secret version is encrypted with a **data key**; the data key is encrypted with a **key encryption key (KEK)** in a KMS/HSM. The store keeps ciphertext plus the wrapped data key - never plaintext.
- Rotating a secret creates a new version encrypted with a fresh data key; old versions stay readable for a grace window so consumers can finish rolling over.
- Rotating the KEK does not mean re-encrypting every secret: re-wrap the data keys lazily or in a background job. That is why there are two layers, and interviewers want to hear it.

## 3. Versions, not overwrites
- `secret(id, name, owner, rotation_days)` and `secret_version(id, secret_id, version, ciphertext, wrapped_key, checksum, state)`.
- `state` moves `active -> previous -> retired`. A plain read returns `active`; a read with `version=N` returns exactly that version, so a consumer is never surprised mid-rollout.
- Checksums let the client detect a corrupted payload before using a broken credential.

## 4. Read path and caching
- Consumers authenticate with their workload identity and a policy says which service may read which path.
- The client fetches at startup, caches in memory with a TTL and watches for version changes; on rotation a long-poll or message tells it to fetch and swap atomically.
- If the control plane is down, consumers keep using the cached version until TTL expiry - availability over freshness, with the TTL bounding staleness.

## 5. Rotation without downtime
- Two phases: write the new credential at the target system, store it as a new version, then retire the old one after consumers confirm use.
- Database credentials use a dual-password window: both valid until the rotate job confirms the switch, then the old one is revoked.
- Automatic rotation is a small adapter per secret type scheduled by `rotation_days`, and it alerts when a secret is past due.

## 6. Audit and tamper evidence
- Every read, write, rotation and policy change appends `audit_event(actor, action, secret_id, version, at, request_id)`.
- Events are hash-chained per day and shipped to append-only storage, so editing or deleting a row is detectable.
- Audit writes are async to keep reads fast, at-least-once with dedupe on `request_id` so none are lost.

## 7. Recovery
- A break-glass path lets a human read a secret with an explicit approval, recorded as its own audit event.
- The KEK in the KMS is the root of trust: back up wrapped keys and document recovery, because losing the KEK loses every secret.

## 8. Trade-offs to name
- **Cache vs freshness:** in-memory cache survives a store outage but the rotation propagation delay must stay within the TTL.
- **Versioned vs latest reads:** versioned reads make rollout safe; clients must handle two versions briefly.
- **Sync vs async audit:** async keeps latency low; the hash chain covers any gap.

## What the interviewer listens for
- Envelope encryption and why KEK rotation avoids bulk re-encryption.
- Versioned secrets, a grace window, dual credentials for rotation.
- A read path that survives the control plane being down.
- An append-only, hash-chained audit log.

**The KMS is unavailable for 10 minutes during a rotation. Which reads fail, which succeed, and what does the cache TTL decide?**
