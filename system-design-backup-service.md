# Design a backup service: the system design interview breakdown

**The prompt:** "Design a backup service for a company's databases, file shares and VMs. Backups must be restorable within minutes, verifiable, and kept for years. Go."

The interview is about **the restore path being the real product**, **incremental snapshots that stay consistent**, and **proving integrity instead of assuming it**.

## 1. Clarify in one breath
- Sources: databases (point-in-time recovery), block volumes, file shares, SaaS data. Policy per source: frequency (hourly/daily), retention (30 daily, 12 monthly, 7 yearly), destination (separate region/account).
- Two goals that differ: RPO (how much data you can lose) and RTO (how fast restore must be). A backup is only useful if it meets both.
- Restores are the metric: a backup that has never been restored is a hypothesis.

## 2. Snapshots and consistency
- Full snapshot on a schedule, incremental (changed blocks or files) in between, with a chain pointing to the last full. Chains are fragile: cap chain length and periodically re-base with a new full.
- Database consistency needs coordination: use the engine's snapshot mechanism or a quiesce hook; a crash-consistent image is the fallback and must be documented.
- Deduplicate chunks by content hash to cut storage; chunk manifests list chunk hashes, so a backup is a manifest plus a chunk set. Encryption per source with keys in a KMS; manifests are signed.

## 3. Storage layout
- Chunks in object storage, immutability via object lock / versioning for ransomware protection; separate credentials so the backup account cannot be deleted by the production account.
- Lifecycle tiers: hot for recent restores, cold/archive for compliance years. Restore from archive needs a thaw step, so policies that promise fast restore don't send those to archive.
- Metadata in a database: `backup(id, source_id, type, started_at, finished_at, status, manifest_hash, size, expires_at)`, `chunk(hash, size, locations)`.

## 4. Verification and monitoring
- After each backup: hash-check the manifest, verify chunk counts and sizes; flag any missing chunk immediately.
- **Automated restore drills:** every day restore a random backup to a sandbox and run a validation query (row counts, checksums, a canary record). Record the result and restore time per source; alert when RPO or RTO is not met.
- Alert on backup that started but never finished, chain gaps, expired chunks still referenced by a manifest (retention bug), and storage growth beyond forecast.

## 5. Restore path
- Restore job: given source and target time, pick the newest full + incrementals covering it, stream chunks to the target, replay logs for PITR. Parallel chunk fetch; checksum as you write.
- Restore to a new location by default (people restoring over production is a classic disaster); provide an exact-overwrite mode with a confirmation step.
- Point-in-time restore for databases needs a continuous log archive separate from snapshots; test it.

## 6. Access, compliance and security
- Who can restore what is a permission; restores of sensitive data are logged. A compromised admin account is the main threat model - immutable retention and separate accounts defeat "delete the backups".
- Retention is a policy with legal holds: a hold blocks expiry and is itself logged.

## 7. Trade-offs to name
- **Frequency vs cost:** hourly incrementals cost little in storage with dedupe but need many restores to verify chains.
- **Cross-region copies vs single-region:** cross-region survives a regional outage but costs egress and complicates consistency - replicate the manifest last, so partial copies are never restored.
- **Fulls vs long chains:** more fulls cost more storage, fewer chains mean simpler restores.

## What the interviewer listens for
- Consistency handled at the source, incrementals with a manifest of hashed chunks.
- Immutable storage in a separate trust domain with its own credentials.
- Automated restore drills that measure RTO and validate data.
- Retention and expiry rules that can't orphan a needed chunk.

**A ransomware attack encrypts production at 03:00 Sunday. The last verified backup is Friday's full. Walk me through what you know and what you cannot know.**
