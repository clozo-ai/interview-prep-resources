# Design an inventory forecasting system: the system design interview breakdown

**The prompt:** "Design a system that forecasts demand for each product at each location every week, so the business can order the right amount of stock."

The interview is about **batch pipelines over messy history**, **forecasts as distributions rather than single numbers**, and **feeding a human decision (the order) rather than making it**.

## 1. Clarify in one breath
- Grain: SKU × location × week. Horizon: 1–12 weeks.
- Inputs: sales history, stockouts (censored demand), promotions, calendar, price changes, lead times.
- Output: a forecast with an interval per SKU/location/week, plus the features that drove it, stored with the model version that produced it.
- Targets: freshness (new forecast before the ordering window), reproducibility for any past forecast.

## 2. History has to be cleaned before it is modelled
- **Stockouts censor demand**: units sold is not demand. Days with zero stock are marked and either excluded or imputed, or the model will under-forecast exactly the items that sell out.
- Returns, cancellations and manual stock adjustments are removed from the demand series before training.
- Promotions and holidays are explicit features with known future values, not noise the model must guess.

## 3. Model choice, kept honest
- Baseline first: moving average and seasonal naive per SKU. If a gradient-boosted model or a hierarchical model cannot beat the baseline in backtest, it does not ship.
- Global model across SKUs beats per-SKU fits when history is short; per-location models help for high-volume stores.
- Predict quantiles (e.g. P10/P50/P90) or fit a distribution, because the ordering decision depends on the asymmetry between running out and holding stock.
- Backtesting walks forward in time, never random splits, and measures what the business cares about: WMAPE plus **service level** and **excess stock**, not RMSE alone.

## 4. The batch pipeline
- Feature table built nightly from the warehouse; training weekly; scoring per location-partition map-reduce job; results written into a forecast table keyed `(sku, location, week, model_version, run_id)`.
- A run is a manifest: input snapshot ids, model version, parameters. Re-running a past week must give the same numbers, so pin the inputs.
- New SKUs with no history fall back to a category-level curve; discontinued SKUs need no forecast but must not silently get old ones.

## 5. Closing the loop
- Forecast consumers are planners: the UI shows the forecast with its interval, the current stock, the lead time, and a suggested order — the planner overrides and chooses.
- Overrides are stored with a reason, and forecast accuracy is measured against the final order to learn where the model is systematically wrong.
- Alerts on drift: if a week's actuals sit outside the P10–P90 band repeatedly for a category, the model needs retraining and the pipeline flags it.

## 6. Failure and idempotency
- A missed nightly run must not leave empty forecasts: re-serve the last good run, clearly tagged, and alert.
- Scoring jobs are partitioned and retried; writing results is upsert on `(run_id, sku, location, week)`, so partial failure is a partial table, not corrupt data.

## 7. Trade-offs to name
- **Granularity vs noise:** SKU×location is noisy, SKU×region is stable but hides store-level differences; hierarchy reconciles the two.
- **Single model vs ensemble:** ensembles help accuracy and hurt explainability and cost.
- **Forecast included vs excluded stockouts:** modelling demand gives the true picture but needs imputation; modelling sales is easy and biased.

**The one line to land:** a forecasting system is mostly a data-hygiene pipeline and an honest backtest, with a distribution as the output because the order decision is asymmetric.
