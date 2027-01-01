# Design a password manager (end-to-end encrypted vault): the system design interview breakdown

**The prompt:** "Users store passwords and notes on your server, sync them across devices, and share a folder with a family member. The server should never be able to read them. Design it."

The interview is about key hierarchy, sync, and the recovery problem. If the server cannot read the vault, how does a user get back in when they forget the password?

## 1. Clarify in one breath
- Zero-knowledge: the server stores ciphertext and cannot decrypt. Auth and encryption keys are separate.
- Sync across devices: multiple devices, offline edits, conflicts.
- Sharing with other users (read-only or read-write) without the server learning the keys.
- Recovery is the hard part: if the password is the only key and it's lost, the data is gone. Users will accept a recovery kit or a weak vault key.

## 2. Key hierarchy — say this early
- **Master password** never leaves the device. Stretch it with Argon2id (memory-hard) → **master key (MK)**.
- **Auth key** = HKDF(MK, "auth"); sent to the server (over TLS) as the login secret, so the server verifies a hash of it, not of the password. Server-side, store a slow hash of it (bcrypt/Argon2).
- **Vault key (VK)** is a random 256-bit key generated at signup, encrypted with MK → `enc(VK, MK)` stored on the server. Everything in the vault is encrypted with VK (or per-item keys derived from VK via HKDF with the item id as salt).
- Why the indirection: changing the master password only re-wraps VK; you don't re-encrypt every item. Sharing gives someone VK (or a sub-key) wrapped with *their* public key, not yours.
- **Sharing:** each user has an X25519 keypair derived from MK. To share a folder, wrap the folder key with the recipient's public key. The server relays the wrapped key; revoking means rotating the folder key and re-wrapping for the remaining members.
- **Two-factor:** TOTP at the server is independent of the encryption key — the server still only sees ciphertext. A hardware key can replace TOTP.

## 3. Sync model
- Every item is a record: `{id, type, ciphertext, nonce, version, updated_at, deleted}`. The server sees metadata (unavoidable: ids, sizes, timestamps) — say that explicitly.
- **Per-item versions** and a server-assigned monotonic `seq` per user. Clients pull "everything with seq > last seen" — simple and reliable. Compaction: server can keep only the latest version per item plus a tombstone for deletes.
- **Conflicts:** offline edits on two devices to the same item produce two versions. Resolve by last-write-wins per field is unsafe for ciphertext; simplest honest answer: keep both, mark a conflict, let the client pick (the 1Password/Bitwarden behaviour) or merge decrypted field by field on the client.
- **Deletes need tombstones** (`deleted: true`), otherwise another device re-uploads the item. Purge tombstones after 30 days.

## 4. Recovery
- **Recovery kit:** at signup, the client generates a random 256-bit recovery key and shows it once (QR + printable). It wraps VK → `enc(VK, recovery_key)` stored on the server. Forgetting the master password = use the kit.
- **Optional weak path:** a "vault PIN" or biometric unlock on a device just wraps MK locally (stored in OS keychain) — convenient, doesn't change the server trust model.
- **No recovery key + forgotten password = data gone.** Say it as a product decision, not a bug.

## 5. Security details worth naming
- **Client-side crypto library** (e.g., libsodium) and **versioned crypto** so the scheme can migrate; each ciphertext carries a `key_version` and AEAD nonce.
- **AEAD** (AES-GCM or XChaCha20-Poly1305) with a unique random nonce per encryption — nonce reuse under the same key is the classic failure.
- **Authenticated metadata:** bind `id` and `type` into the AEAD additional data, so the server cannot swap two items' ciphertexts.
- **Tamper detection:** the server is untrusted; a client can detect a rollback (server serving old ciphertext) via a per-user signed version counter, at the cost of complexity. Mention as a follow-up.
- **Rate limits and breach-resistant login:** slow KDF on the client + Argon2 on the server, uniform error messages, lockout with exponential backoff.

## 6. Follow-ups to be ready for
- *"How does autofill work?"* — A browser extension holds unlocked VK in memory (memory-only, auto-lock), matches by domain (a "never autofill the same password twice" check), and fills via content script. The server is not in the hot path.
- *"How do you change the master password?"* — Decrypt VK with old MK, re-encrypt with new MK, send new `enc(VK, MK)` and new auth key; items untouched. Other devices are logged out and re-unlock with the new password.
- *"What if a device is lost?"* — It holds MK while unlocked; users can revoke the device's session (server-side token) and rotate shared keys. True forward secrecy for a stolen unlocked vault is out of scope — say it.
- *"How big can the vault get?"* — Metadata rows are small; attachments (images in secure notes) go to object storage, encrypted client-side before upload, with a per-attachment key wrapped by VK.
- *"Why not encrypt server-side?"* — Simpler, searchable, but then a breach or a subpoena exposes everything. Zero-knowledge is the requirement in the prompt.

## 7. What to say first
"Client-side crypto with a key hierarchy: the master password is stretched with Argon2id to a master key; it wraps a random vault key, and the vault key encrypts every item with AEAD. The server stores the wrapped vault key, a hash of a derived auth key, and ciphertext with per-item versions and tombstones for sync. Sharing wraps a folder key with the recipient's public key; recovery is a one-time recovery key that wraps the vault key. The server never sees a plaintext password."
