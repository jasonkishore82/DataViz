# Phase 20 — Model Tab: One-Click Prediction

**Ratings:** Complexity 3/5 · Risk Medium (training time on a laptop CPU; leakage making results falsely good; explaining results to non-experts) · Effort 3 days · Priority Must-have

## Goal
Pick a target (e.g. price) → the app prepares features, trains and compares a few models with proper validation, shows metrics in plain language and feature importance, and saves the best model for the what-if simulator.

## Scope
**In:** target picker with problem-type detection (regression/classification), feature selection with leakage warnings pre-checked off (Phase 10), automatic preprocessing (impute, encode, scale, date parts), model comparison (baseline, linear/logistic, random forest, histogram gradient boosting), k-fold CV, metrics (R²/MAE/RMSE; accuracy/F1/ROC-AUC), plain-English summary, feature importance (permutation), residual/actual-vs-predicted charts, save model artifact, training job with progress + cancel.
**Out:** hyper-parameter search beyond small grids; time-series forecasting; deep learning.

## Library research
| Candidate | Licence | Assessment |
|---|---|---|
| **scikit-learn** | BSD-3 | Pipelines, `HistGradientBoosting*`, permutation importance, CV — everything needed; already bundled since Phase 02 |
| LightGBM / XGBoost | MIT / Apache | Slightly better accuracy; extra native DLLs to package; little gain at ≤500k rows vs HistGB |
| PyCaret / FLAML (AutoML) | MIT | PyCaret heavy & pins old deps ⏳; FLAML (MIT, Microsoft) lightweight AutoML ⏳ — consider as optional "Try harder" mode |
| SHAP | MIT | Rich explanations but heavy (numba) → packaging cost; permutation importance + partial dependence from sklearn suffices v1 |

**Decision:** **scikit-learn only** for v1 (pipelines + HistGradientBoosting + permutation importance + partial dependence). Reason: zero extra packaging risk, fast on CPU, good accuracy. Revisit FLAML for an optional "longer search" later.

## Technical design
- `engine/ml/prepare.py` (column roles from semantic types; drop IDs/text; date → year/month/dow), `train.py` (candidates, CV, time budget), `explain.py` (permutation importance, PDP), `store.py` (joblib artifact in `<project>/models/<id>.joblib` + metadata in `models` table).
- Data pulled from DuckDB to numpy/pandas (fits in RAM at ≤ 50 MB); sample to 200k rows for CV if larger, final fit on all.
- `POST /projects/{id}/models/train` → job (progress per model/fold) · `GET /models` · `GET /models/{mid}` (metrics, importance, charts data) · `DELETE /models/{mid}`.
- Frontend `features/model/`: `TargetPicker`, `FeaturePicker` (leakage badges), `TrainingProgress`, `Leaderboard`, `ModelSummary` ("The model explains 82% of price variation; typical error ±₹4.1 L"), `ImportanceChart`, `ActualVsPredicted`.
- Currency/number formatting from Settings → Data.

## Tasks
1. Preparation + training + metrics + tests on synthetic data with known relationships.
2. Leakage integration (excluded by default with explanation; user can override with warning).
3. Job progress + cancel; time budget (default 60 s).
4. UI + plain-language summaries.

## Acceptance criteria & tests
- Housing sample, target `price`: training completes < 60 s on the laptop; best model clearly beats baseline; `area_sqft`, `city`, `bedrooms` rank high.
- Leakage column excluded by default; including it shows a warning and suspiciously high score banner.
- Model saved and listed after restart.

## Dependencies
Phases 10, 11.
