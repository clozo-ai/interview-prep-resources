# Design a collaborative document editor: the system design interview breakdown

**The prompt:** "Design a Google-Docs-style editor: several people type in the same document at the same time, see each other's cursors, and nothing is ever lost."

The interview is about **concurrent edits converging**, **presence that is cheap**, and **persistence that is separate from collaboration**.

## 1. Clarify in one breath
- A document is a sequence of operations on text; multiple clients apply them concurrently and must converge to the same result.
- Features: live editing, remote cursors and selections, comments, version history, offline tolerance.
- Targets: edits appear for others in well under a second; no lost keystrokes; a document survives a server crash.

## 2. Convergence: OT or CRDT
- Choose one and defend it. **OT** (operational transform): a central server orders operations and transforms concurrent ones; state is small but the transformation logic is subtle.
- **CRDT** (e.g. sequence CRDT): operations commute by construction, so peers can merge without a central orderer; state grows unless you compact with tombstones and snapshots.
- For a centralised product, OT with a single authority per document is simpler to reason about; CRDT pays off when peers must merge offline.
- Either way, an operation carries a client id and a sequence number, and the server acknowledges the version it was applied at.

## 3. Session and transport
- Each open document has a **session server** holding the authoritative in-memory document and the ordered operation log. Clients connect over a WebSocket to the session for that document.
- Operations from a client are sent in order, acknowledged with a version; the client keeps unacknowledged ops and rebases or replays them on reconnect.
- If the session server dies, another instance replays the op log from storage to rebuild state, then clients reconnect with their last acked version.

## 4. Persistence
- The op log is appended to durable storage (batched), and periodic snapshots are written so replay is bounded.
- A snapshot is `(doc_id, version, state)`; the log keeps ops after the snapshot's version. Recovery takes the latest snapshot and replays forward.
- Storage and session are separate services: the session is hot memory, storage is durable. Backpressure: if the log write lags, the session buffers and alerts, it does not block typing.

## 5. Presence
- Cursors, selections and "who is here" are ephemeral and **not part of the document**. They ride a separate channel, throttled (e.g. 20–30 updates per second per client) and dropped when stale.
- Presence is keyed by `(doc_id, client_id)` with a short TTL; a disconnected client's cursor disappears on heartbeat timeout.
- Never persist cursors in the op log — they would bloat history and version the document for no reason.

## 6. Comments and history
- Comments anchor to a position that moves as text is edited: store the anchor as an operation-aware marker (a stable character id or a range that is transformed with edits) rather than a raw index.
- History is the op log grouped by session or by named version; restoring a version is creating a new version from an old snapshot, not rewinding the log.

## 7. Trade-offs to name
- **OT vs CRDT:** OT is compact and server-ordered but hard to get right; CRDT is easier to merge offline but heavier in metadata.
- **Single session server vs sharded document:** one server per doc is simple and serialises edits; very large docs need sub-document sharding and then cross-shard ordering.
- **Eager snapshots vs long replay:** frequent snapshots cost write bandwidth, rare ones cost recovery time.

**The one line to land:** a collaborative editor is an ordered operation log with a hot in-memory session per document, and presence is a throwaway side channel that never touches the log.
