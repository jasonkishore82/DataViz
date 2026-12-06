# Phase 07 — Semantic Type Detection

**Ratings:** Complexity 3/5 · Risk Medium (accuracy: PIN/ZIP codes read as numbers, IDs vs measures, ambiguous date formats) · Effort 2–3 days · Priority Must-have

## Goal
Assign every column a **semantic type** (beyond storage type) with a confidence score and reasons, store it, let the user override it, and make the rest of the app use the effective type.

## Scope
**In:** semantic types: `numeric_continuous`, `numeric_discrete`, `currency`, `percentage`, `categorical`, `boolean`, `date`, `datetime`, `text`, `id`, `postal_code`, `latitude`, `longitude`, `country/state/city` (geographic), `email`, `url`, `phone`, `constant`, `empty`. Detection engine, reasons ("92% of values have leading zeros"), override API, re-casting of `current` when override implies a storage change (e.g. numeric → text for PIN codes).
**Out:** UI for overrides (08), cleaning ops (11).

## Library research
| Candidate | Licence | Status | Notes |
|---|---|---|---|
| **visions** (semantic typesets) | BSD | ⏳ low recent activity — verify | Used historically by pandas-profiling; extensible type graph |
| **Woodwork** (Alteryx) | BSD-3 | ⏳ verify maintenance (Alteryx OSS slowdown) | Logical types incl. PostalCode, LatLong, EmailAddress, URL |
| **DuckDB sniffer + custom rules** | MIT | Active | Storage types are already detected at import; semantic layer = ~300 lines of rules over DuckDB aggregates |
| fg-data-profiling type inference | MIT ✅ (renamed from ydata-profiling, v4.19.1 Apr 2026, import `data_profiling`) | Active | Its types are coarse (Numeric/Categorical/DateTime/Text/Boolean) |

**Decision (provisional):** **Custom rule engine on DuckDB aggregates**, borrowing rule ideas from Woodwork/visions. Reason: the libraries above either look under-maintained or are pandas-bound (forcing a full copy into pandas), and none cover our UX needs (confidence + human-readable reasons + geo/ID heuristics). Re-check Woodwork maintenance at phase start; adopt it if active and fast enough on 500k rows.

## Technical design
- `engine/types/detector.py`: one SQL pass per column computing: null %, distinct count/ratio, min/max, leading-zero %, all-integer flag, value length stats, regex hit rates (email/url/phone/postal), parse-success rates for dates (`TRY_STRPTIME` across candidate formats; prefer unambiguous ISO; detect day-first via values > 12), value ranges for lat/lon, column-name hints (`id`, `zip`, `pin`, `lat`, `lng`, `date`, `price`, `%`).
- Scoring: each rule votes with weight → top type + confidence + `reasons[]`.
- Results stored in `columns.detected_type`, `columns.detection_json`; effective type = `override_type ?? detected_type`.
- `PATCH /projects/{id}/columns/{name}` `{override_type}` → recompute `current` via a `cast` step (so it's undoable — integrates with Phase 11 op model; in this phase implemented as a system step).
- `GET /projects/{id}/columns` → list with type, confidence, reasons, icon key.

## Tasks
1. Labelled test set: 60+ columns from fixtures + housing sample with expected types.
2. Implement detector + scoring; tune on test set.
3. Override endpoint + recast (keeps original values in `raw`).
4. Performance: all columns of 500k × 30 in < 2 s.

## Acceptance criteria & tests
- ≥ 95% accuracy on the labelled set; `pin_code` → `postal_code` (text, leading zeros preserved); `listing_id` → `id`; `sold_date` → `date`; lat/lon detected.
- Override survives restart and changes downstream type everywhere.
- Each detection exposes at least one human-readable reason.

## Dependencies
Phase 06.
