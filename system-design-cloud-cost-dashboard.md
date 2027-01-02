# Design a cloud cost dashboard: the system design interview breakdown

**The prompt:** "A company spends millions a month across three clouds. Design a system that ingests billing data, shows cost by team and service, detects anomalies, and attributes spend to the right owner. Go."

The interview is about **late, messy, high-volume billing data**, **allocation rules that are contested between teams**, and **anomaly detection that isn't noise**.

## 1. Clarify in one breath
- Billing files arrive daily (and sometimes hours late) per cloud account: line items with usage, price, discounts, credits, tags.
- Consumers: finance (monthly close, showback/chargeback), engineering (per-service cost, unit cost), and alerting (anomalies).
- The hard problem is **attribution**: shared costs (support, networking, shared clusters) and missing or wrong tags.

## 2. Ingestion
- Each cloud exports a file to object storage; the ingester validates schema, checksums, and landing time. Files are immutable: re-ingest is idempotent per `(provider, account, billing_period, file_key)`.
- Raw line items land in a columnar store partitioned by billing date and account; normalise currency, units, and sku names into a common schema.
- Late adjustments happen: a credit or a discount can appear for a past period. Keep corrections as new rows with an `adjustment_for` link, never overwrite closed months; restatements are visible in reports.

## 3. Attribution
- Tags (team, env, owner) come from the cloud resources, but coverage is partial. Build a dimension table mapping accounts/projects/clusters to teams, and a rules engine for untagged spend: e.g. shared Kubernetes cost split by namespace resource requests.
- Every allocation rule is versioned with an effective date; changing a rule re-runs only the affected periods, and reports note which rule version applied.
- Show **unallocated** cost explicitly rather than silently spreading it; a weekly nudge lists untagged resources to fix.

## 4. Reporting and unit economics
- Pre-aggregated daily rollups by (team, service, env, cost type) serve dashboards fast; detail queries hit the line-item store with limits.
- Unit costs: cost per request, per customer, per build. Requires a usage metric joined to cost by day; this is what engineering actually acts on.
- Budgets and forecasts: linear forecast from month-to-date plus seasonality; budget alerts at thresholds with the top movers attached.

## 5. Anomaly detection
- Baseline per (team, service) with day-of-week seasonality and a band; alert on a spike that exceeds both a percentage and an absolute money threshold, sustained for more than one interval.
- Deployments and new resources are common causes: correlate spikes with change events from the cloud audit logs and CI.
- Suppress known spikes (monthly batch jobs) by tagging them as expected; alert fatigue kills the feature faster than missed alerts.

## 6. Scale and freshness
- Billing data is huge but arrives once a day: batch ingestion and batch rollups are fine. Near-real-time cost is a separate, rougher stream from usage metrics if needed - label it as an estimate.
- Idempotent jobs, re-runnable per day; queries served from a warehouse layer, with the raw store as the source of truth.

## 7. Trade-offs to name
- **Showback vs chargeback:** showback informs, chargeback bills internal teams; start with showback, then transfer with agreed rules.
- **In-house vs vendor:** billing quirks per provider are deep; the build is justified by custom attribution and unit economics.
- **Granularity vs cost:** hourly line items are expensive to keep for years; keep daily rollups long-term, detail for a window.

## What the interviewer listens for
- Idempotent ingestion of immutable, late, corrected billing files.
- Versioned allocation rules with explicit unallocated spend.
- Pre-aggregated rollups plus unit-cost joins to usage metrics.
- Anomaly detection with thresholds, seasonality and correlation to deployments.

**Finance closes the month on the 5th, and on the 7th a cloud posts a credit for last month. What changes in your data model and reports?**
