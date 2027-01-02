# Design a model registry: the system design interview breakdown

**The prompt:** "Design the service that stores every model version a team trains, its metadata and metrics, and lets them promote a version to staging and production with a rollback path."

The interview is about **immutable artefacts**, **a promotion state machine with approvals**, and **serving systems that must fetch one exact version by name**.

## 1. Clarify in one breath
- Actors: trainer (registers versions), reviewer (approves promotion), serving system (pulls the production version), auditor.
- Objects: `model`, `version`, `artefact` (weights file), `run` (training metadata), `stage_transition`.
- Targets: a version's bytes never change after registration, every promotion is attributable, serving resolves `model@production` in milliseconds.

## 2. Version identity is content-addressed
- A version is `(model_name, version_number)` plus the content hash (sha256) of its weights; the hash is the true identity, the number is a human label.
- Registration uploads artefacts to object storage under `models/<name>/<hash>/`, writes metadata in a transaction, and rejects a duplicate hash with new metadata unless forced — the same bytes do not become two versions silently.
- Metadata is itself versioned: metrics or description edits append a metadata revision, they do not rewrite the version row that an audit already points at.

## 3. The promotion state machine
- Stages: `none -> staging -> production -> archived`, and a version can go back `production -> staging` on rollback.
- A transition is a row `(version_id, from_stage, to_stage, actor, reason, created_at)` in an append-only table; the current stage is a projection over transitions, so the history is the truth.
- Only one version per model is `production` at a time: the transition that promotes a new one demotes the previous one in the same transaction under a lock on the model row.

## 4. Approvals and guardrails
- A promotion policy per model: to production requires N approvals (not the author), or automatic if the candidate beats production on a named evaluation metric by a margin.
- The guardrail check reads the evaluation results stored on the version (not the training job's claim) and records the decision with the values, so an automatic promotion is still explainable.
- Serving systems subscribe to a change feed: when `model@production` moves, they receive `(name, new_hash)` and fetch the artefact from object storage directly; the registry only hands out signed URLs and metadata, not bytes.

## 5. Runs and lineage
- A training run row captures hyperparameters, dataset snapshot id, code commit and environment, and links to the version it produced; the registry answers "which data trained the model in production".
- Metrics are stored as typed observations per run, with the evaluation dataset named, so comparing two versions is a join rather than free text.
- Deletion is soft: archiving a version hides it from default listings but keeps artefacts until a retention policy says otherwise, because a production rollback target must still exist.

## 6. What serving needs
- A tiny read-optimised endpoint `GET /models/{name}/production` returning `{hash, artefact_uri, metadata}` cached at the edge for seconds; a version pin `@hash` bypasses the pointer and is immutable forever.
- Serving keeps its own local cache of weights by hash and verifies the hash on load; a mismatch is a hard failure, not a warning.
- Canary is a property of the serving layer's routing config keyed by hash, and the registry records that a hash was canaried — the registry does not implement traffic splitting.

## 7. Trade-offs to name
- **Metadata in the database, bytes in object storage vs a binary store:** object storage is cheap and durable, the database stays small and transactional; a binary store is simpler for small models and does not scale to multi-GB weights.
- **Approval flows vs automatic promotion:** approval is slow and safe; automatic promotion is fast and needs trusted metrics and a rollback that takes seconds.
- **One global production pointer vs per-environment pointers:** one pointer is easy to reason about; per-environment pointers (staging, canary, prod) make staged rollout explicit at the cost of more state.

**The one line to land:** a model version is immutable content-addressed bytes with append-only stage transitions, one locked production pointer per model, and serving systems that resolve a pinned hash and verify it on load.
