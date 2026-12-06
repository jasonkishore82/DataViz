# Phase 10 — Profile Tab & Data Health Score

**Ratings:** Complexity 3/5 · Risk Medium (balancing instant speed vs depth; leakage heuristics producing false alarms) · Effort 3 days · Priority Must-have

## Goal
Profile the dataset automatically right after import (no prompt): distributions, missing values, duplicates, outliers, correlations, a 0–100 data health score, an issues list that feeds tab badges ("5 issues"), and leakage warnings.

## Scope
**In:** profile job triggered on import/re-clean; overview cards; per-column profile cards; missingness matrix; duplicate rows; outliers (IQR + robust z); correlation matrix (Pearson/Spearman for numeric, Cramér's V for categorical, correlation ratio for mixed); health score with explained deductions; issues model `{id, severity, column, kind, message, fix_op?}`; leakage warnings vs a chosen/likely target; badges endpoint.
**Out:** applying fixes (11); full HTML report export (22 may embed).

## Library research
| Candidate | Licence | Status | Assessment |
|---|---|---|---|
| **fg-data-profiling** (formerly ydata-profiling; import `data_profiling`) | MIT ✅ | v4.19.1, Apr 2026 ✅ | Deep, but pandas-based, heavy deps (matplotlib, seaborn, etc.), slow on 500k rows, produces HTML not structured UI data. Good for an *optional* "Full report" export |
| **skrub `TableReport`** | BSD-3 | ⏳ verify 2026 activity | Lightweight, association ranking (Cramér's V) ✅; HTML-oriented |
| **DuckDB `SUMMARIZE` + Polars/numpy/scipy** | MIT/BSD | Active | Native speed on our store, returns structured JSON for our own UI |

**Decision:** **Instant profile = DuckDB `SUMMARIZE` + targeted SQL/Polars computations** (structured JSON → our UI). **Optional "Detailed report" = fg-data-profiling** in a background job, only if bundle size impact is acceptable (measure in packaged build; otherwise drop). Reason: the profiling libraries produce HTML and are too slow/heavy for "instant on drop"; the computations themselves are standard formulas, while the *value* is in the UI.

## Technical design
- `engine/profile/`: `overview.py`, `columns.py`, `missing.py`, `duplicates.py`, `outliers.py`, `correlations.py`, `health.py`, `leakage.py`, `issues.py`.
- Health score = 100 − weighted deductions (missing %, duplicate rows %, constant columns, high-cardinality text in categorical, type inconsistencies, outlier share, rejected rows), each deduction listed with "why" + "fix".
- Leakage heuristics vs target T: |corr| > 0.95; column name contains target name (`price_per_sqft` when T=`price`); column is deterministic function of T (R² ≈ 1 from 1-feature model); future-dated columns relative to a date (e.g. `sold_date` when predicting listing price — warn only); ID columns with high predictive power.
- Profile cached in `project.sqlite.profile_cache` keyed by data version hash; invalidated when steps change.
- `GET /projects/{id}/profile` · `POST /projects/{id}/profile/run` · `GET /projects/{id}/issues` · `GET /projects/{id}/badges` → `{profile: 5, clean: 3, model: 0}`.
- Frontend `features/profile/`: `HealthScoreCard`, `IssuesList` (each with "Fix" → Clean tab with op preloaded), `ColumnProfileGrid`, `CorrelationHeatmap` (Vega-Lite), `MissingnessChart`, `LeakagePanel`.

## Tasks
1. Profile computations + tests with known synthetic data (exact expected values).
2. Health score + issues model + badges.
3. Leakage detectors + tests (housing sample's planted leakage column flagged).
4. UI with progressive rendering (overview first, correlations after).
5. Benchmark on 500k rows (< 3 s overview, < 10 s full).

## Acceptance criteria & tests
- Importing housing sample automatically shows profile; Profile tab badge shows issue count.
- Planted issues (missing values, duplicate rows, outliers, PIN code type) all appear as issues.
- `price_per_sqft_listed` flagged as leakage when target = `price`.
- Health score explanation sums correctly to the displayed score.

## Dependencies
Phases 07, 08.
