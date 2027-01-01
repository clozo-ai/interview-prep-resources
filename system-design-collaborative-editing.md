# Design a collaborative document editor (Google Docs-style): a system design interview breakdown

This question tests whether you understand that the hard part is not storage - it is concurrency. Two people editing the same paragraph at the same millisecond must end up with the same document. Get the model right early (a sequence of operations, not a mutable blob) and the rest is plumbing.

## 1. Requirements

- **Real-time editing**: median edit propagates to other viewers in under 200 ms.
- **Offline tolerance**: a client can keep typing without a connection and reconcile later.
- **History**: version history that is not just "save a snapshot every 5 minutes" if you claim "restore any version".
- **Access control**: viewers, commenters, editors; per-document.
- **Scale**: documents are small (KB to a few MB); the load is per-document concurrency, typically 2-30 simultaneous editors, a few documents with thousands of live viewers.

## 2. The core model: operations, not documents

Each edit is an operation like `insert( pos: 42, chars: "hello" )` or `delete( pos: 10, len: 3 )`. A document is the initial content plus an ordered log of operations with server-assigned revision numbers. Every client has a local copy and knows the last revision it has applied. State the difference between the two approaches:

- **OT (operational transformation)**: the server orders concurrent operations and transforms them against each other so positions stay valid. Google Docs, and a fine answer.
- **CRDT (conflict-free replicated data type)**: operations commute by construction; no transform step, more metadata per character. Good for offline-heavy systems (Figma-style whiteboards, local-first apps).

Pick one, justify it in a sentence, and do not mix both.

## 3. Document flow

- WebSocket connection per open document to a gateway; the gateway tracks who is in which document.
- A **document actor/session** owns the canonical operation log for that doc: authenticates, assigns revision numbers, applies the transform, appends to the log, and broadcasts to everyone in the room.
- Persistence: append the op log to storage (every few hundred ms or every N ops, whichever comes first); snapshot the state at intervals so replay is bounded.
- Presence (cursor position, names) is ephemeral - sent over the same socket but never persisted.

## 4. Ordering and conflicts with one concrete example

Two clients at revision 7: A inserts "x" at position 5; B deletes position 4-6. The server receives A first, assigns revision 8. When B's op arrives it must be **transformed** against A's change before applying: the deleted range shifts if A's insertion lands before it. The server sends B the transformed revision-8 op. Clients apply their own changes optimistically and reconcile when the server ack arrives.

The two rules to say out loud: the server is the single ordering authority, and every client applies operations in server revision order. That is what makes eventual convergence hold.

## 5. Offline edits

A client that was offline holds a chain of unacked ops. On reconnect it sends the op plus `base_revision`. The server folds it through every op since that revision (the transform loop) and replies with the transformed ops. Merging is where CRDTs shine if you expect a lot of this; with OT, limit offline chains (e.g. 500 ops) by collapsing them into a snapshot when needed.

## 6. Storage and history

- The log is the source of truth; snapshots are a cache. `(doc_id, revision, ops)` and `(doc_id, revision, state_blob)`.
- History UI = replay from a snapshot to a revision (or store periodic snapshots every, say, 100 ops).
- Keep the hot document state in memory in the document actor; a doc with a few MB is cheap.
- Large documents are partitioned into blocks/paragraphs with independent logs if you want to say it - but for a 30-page doc a single log is fine and simpler.

## 7. Failure modes

- **Gateway dies**: the doc actor is the owner; clients reconnect to another gateway that routes to the same actor (or the actor reloads from log + snapshot). Acks must be idempotent by client op id so a retry is not duplicated.
- **Network slow for one client**: it queues and catches up; others are unaffected because the server acks immediately, not waiting for everyone.
- **Hot document (a 10k-viewer read-only doc)**: viewers get a separate read-only broadcast fan-out (stream of ops), while editors go through the actor. Sticky sessions on the gateway for the room.
- **Split brain**: never let two actors own the same doc; lease it in a coordination store.

## 8. The follow-up questions to expect

- "What about undo?" - per-client undo stack; undo is an operation that gets transformed like any other.
- "What about comments and suggestions?" - comment anchors are references to operation positions that must be transformed too; that is a nice detail to raise.
- "Why not just last-write-wins the whole doc?" - because two people typing in different paragraphs would silently delete each other's work.

## 9. The answer in one sentence

A per-document actor orders operations and transforms concurrent edits; clients keep a local copy, apply pending ops optimistically, and resynchronise from a versioned log on reconnect. Everything else - auth, snapshots, presence - hangs off that spine.

Say the OT-vs-CRDT choice out loud, then show ordering, then failure modes. Most candidates fail by never saying who orders the operations.

Rehearse this one with a timer; the free question library at [interview.clozo.ai/q](https://interview.clozo.ai/q?utm_source=github&utm_medium=organic&utm_campaign=50ch) has the breakdowns and follow-ups. Interview Clozo is a real-time AI interview copilot for Mac and Windows.
