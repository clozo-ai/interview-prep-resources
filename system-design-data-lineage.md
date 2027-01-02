# Design a data lineage system: the system design interview breakdown

**The prompt:** "Design the service that answers: where did this number come from, what breaks if this table changes, and who touched this pipeline last week?"

The interview is about **a graph built from other systems' metadata**, **impact analysis across a DAG**, and **provenance that survives pipelines people wrote without telling you**.

## 1. Clarify in one breath
- Inputs: SQL queries from warehouses, job definitions from orchestrators, BI dashboards, streaming jobs.
- Outputs: a lineage graph `dataset -> transformation -> dataset`, column-level where possible, with owners and run history.
- Targets: a lineage query returns in under a second for a table's immediate graph; impact analysis can walk hundreds of nodes.

## 2. Where lineage comes from
- Push: orchestrators and dbt-like tools emit lineage events when a job definition changes (task reads X, writes Y).
- Pull: a parser reads SQL from the warehouse's query history and extracts input and output tables; a second pass maps select-list expressions to output columns for column-level lineage.
- Runtime: each successful job run reports the actual inputs and outputs it read and wrote; runtime lineage is the truth when a static parser misses dynamic SQL, so both are stored with a source field.

## 3. Modelling the graph
- Nodes are datasets (table, view, topic, dashboard) identified by a canonical id; edges are transformations with `job_id`, `run_id`, `source` (`static` | `runtime`), and a timestamp.
- Keep two layers: the **declared** graph (latest static edges per job) and the **observed** graph (last N runtime runs). The UI shows declared, and flags nodes where observed disagrees.
- Versioning: a job definition change writes a new edge set and closes the old one with `valid_until`, so "what was the graph on 3 January" is answerable.

## 4. Impact analysis
- Downstream impact is a BFS/DFS over out-edges with a visited set, bounded by depth and capped in node count; column-level impact filters to edges that touch the given column.
- Precompute transitive closures only for high-fan-in core tables (refreshed on change); ad-hoc traversal covers the rest and is fine for hundreds of nodes.
- Impact results carry the path, not just the set of nodes: "report X breaks because it reads table Z through view Y" is the answer people actually need.

## 5. Freshness and scale
- Most graphs are small (tens of thousands of edges); a relational edge table with indexed `src` and `dst` is enough. Do not reach for a specialised store before measuring.
- Ingestion is event-driven: metadata events go on a queue, are deduplicated by `(job_id, version)`, and upserted; a nightly full sync catches anything the event stream missed.
- The API serves the UI's "lineage around this node" request from an edge table in two indexed queries (up and down, depth 3) and caches the result for minutes.

## 6. Provenance for people
- Every edge stores the owner of the job and the owner of the dataset, so impact analysis can name who to page.
- Run history links lineage to outcomes: a failed run attaches to the same nodes it usually touches, so the UI can show "last failure here" next to the table.
- A "why is this number different" view compares two runs of the same output and walks up the lineage to the first upstream input whose values changed — the most requested feature in any lineage tool.

## 7. Trade-offs to name
- **Static parsing vs runtime capture:** static is complete for declared jobs and blind to dynamic SQL; runtime is exact for what ran and needs every job to emit. Store both and reconcile.
- **Graph database vs relational edges:** a graph store makes traversal a first-class query; relational edges are easy to index and operate, and suffice at typical size.
- **Column-level everywhere vs table-level first:** table-level is cheap to build and answers most impact questions immediately; column-level is the expensive win for money-critical pipelines.

**The one line to land:** lineage is a versioned graph assembled from declared job definitions plus observed runtime reads and writes, queried by bounded traversal that returns paths and owners, not just a list of tables.
