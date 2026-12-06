# Phase 21 — What-If Simulator

**Ratings:** Complexity 2/5 · Risk Low (main risk: users trusting extrapolations outside training range) · Effort 1–2 days · Priority Should-have

## Goal
Using a saved model, let users change inputs (area, bedrooms, city…) with sliders/dropdowns and instantly see the predicted value, a plausible range, and which inputs drive the change.

## Scope
**In:** input form generated from model features (numeric sliders bounded by observed range, categorical dropdowns, date pickers), start from "typical" row or any selected row from the grid, instant prediction (debounced), prediction interval (quantile models or CV residual-based band), "out of range" warnings, scenario save/compare (A vs B), sensitivity chart (vary one input, plot prediction — partial dependence for that row / ICE).
**Out:** batch scoring of new files (later; easy add).

## Library research
- Predictions & ICE curves: **scikit-learn** (`predict`, `partial_dependence` with `kind="individual"`) — already used; no new deps.
- Intervals: sklearn `HistGradientBoostingRegressor(loss="quantile")` for 10th/90th percentile models trained alongside (Phase 20 option) vs **MAPIE** (BSD-3, conformal prediction ⏳ verify maintenance & size). Decision: start with **residual-quantile band from CV** (simple, honest); evaluate MAPIE at phase start.
- UI sliders: **shadcn Slider** (Radix) — no extra library.

## Technical design
- `POST /models/{mid}/predict` `{inputs}` → `{prediction, low, high, warnings[]}` (< 50 ms; model kept warm in memory LRU).
- `POST /models/{mid}/sensitivity` `{inputs, feature}` → curve points.
- Scenarios: `scenarios(id, model_id, name, inputs_json, created_at)` in project.sqlite.
- Frontend `features/model/WhatIf.tsx`: input panel, big prediction readout with band, contribution bar (difference vs baseline via ICE deltas), scenario chips.

## Tasks
1. Predict + sensitivity endpoints + tests (monotonic synthetic relationships).
2. Auto-generated input form with bounds; row-to-inputs from grid selection.
3. Scenarios save/compare.

## Acceptance criteria & tests
- Increasing `area_sqft` increases predicted price on housing sample; update appears < 150 ms after slider stops.
- Value outside observed range shows warning.
- Scenarios persist after restart.

## Dependencies
Phase 20.
