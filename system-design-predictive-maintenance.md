# Design a predictive maintenance system for factory machines: the system design interview breakdown

**The prompt:** "Design a system that watches 10,000 factory machines (vibration, temperature, current sensors), predicts failures before they happen, and opens a work order when a machine is likely to fail in the next 72 hours."

The interview is about **streaming sensor aggregation with alerting that has to be better than a threshold, and a feedback loop that measures whether the predictions were right**.

## 1. Clarify in one breath
- Actors: machine with sensors (1 Hz–10 kHz vibration), edge gateway, ingest, feature store, model service, work-order system, maintenance technician.
- Objects: `machine` (line, model, install date), `sensor_reading`, `window_feature`, `prediction` (machine, horizon, probability, model_version), `work_order`.
- Targets: 10k machines × ~20 channels ≈ 200k values/s; prediction refreshed every 5–15 minutes; false alarms cost a technician visit, missed failure costs a stopped line.

## 2. Edge first: don't ship raw high-frequency data
- Vibration at 10 kHz is 600k samples/min per sensor; shipping that to the cloud is wasteful. The gateway runs **windowing + feature extraction** locally: RMS, kurtosis, crest factor, FFT band energies, temperature trend over 1-minute windows. Only features (a few hundred numbers per window) go upstream.
- The edge buffers an hour and uploads in batches with at-least-once semantics; features are keyed `(machine, channel, window_start)` and deduplicated on ingest.

## 3. Store and feature pipeline
- Raw features land in a time-series store partitioned by `(line, day)`. A streaming job computes rolling aggregates (1h / 24h / 7d drift vs a machine's own baseline) into a **feature store** that serves both training and online inference with the same definitions.
- Machine baselines are per machine, not per model class: a bearing that vibrates more from day one is normal for that unit. Store `baseline_ema` and `z-score` per feature.

## 4. Detection: thresholds are the baseline, not the answer
- Start with simple rules: z-score of a feature sustained for N windows, or a rising trend in temperature with flat load. They are transparent and hard to beat for obvious faults.
- Layer a supervised model where labels exist: failures logged in work orders give positive labels (machine failed within 72h), and normal periods give negatives. Keep the model per machine family (pump, compressor, conveyor) — vibration signatures don't transfer across types.
- Output a calibrated probability, not a score, so the threshold maps to "we accept 1 false alarm per 20 tickets" as an explicit business choice.

## 5. Alerting: from prediction to work order
- A prediction above threshold opens a `work_order` suggestion with the evidence (which channel, which feature, trend); high confidence auto-creates the ticket, medium confidence goes to a technician review queue. Deduplicate: one open ticket per machine — don't spam a new one every 15 minutes.
- Suppress alerts when the machine is already in maintenance mode or the work order is open; close the loop when the ticket is resolved with the actual root cause, which becomes a new training label.

## 6. What the interview is really checking
- Edge pre-aggregation to cut bandwidth; feature keying and dedupe.
- Per-machine baselines and a shared feature store for train/serve consistency.
- Calibrated probabilities and ticket lifecycle (dedupe, suppression, feedback labels).
- Label strategy from work-order history.

**Trade-offs to name:** edge features (cheap bandwidth, less raw data later) vs raw upload (flexible, expensive); rules (explainable, brittle) vs ML (better recall, needs labels); auto-ticket (fast, false-alarm cost) vs human review (accurate, slower); per-machine model (precise, needs data each) vs per-family model (shared, less precise).

## 7. Follow-up that separates candidates
"The model was trained on 30 failures, and last month it fired 80 tickets, 10 of which were real." Answer: 80 tickets for 30 failures is precision that doesn't match the calibration target, so recalibrate on recent data (isotonic/Platt on a holdout) and raise the operating threshold; also check feature drift — a sensor replacement changes the baseline and should reset that machine's baseline, which is a known cause of false alarms.

## 8. The 60-second summary
Sensor → edge windowing and feature extraction → batched dedup ingest → time-series + per-machine baselines → feature store → rules + calibrated model per machine family → deduplicated work order with evidence → resolved tickets feed labels.
