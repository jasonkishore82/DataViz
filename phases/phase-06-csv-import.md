# Phase 06 — CSV Import Engine

**Ratings:** Complexity 3/5 · Risk Medium (real-world CSVs: odd encodings, mixed delimiters, ragged rows, BOMs, quoted newlines) · Effort 2–3 days · Priority Must-have

## Goal
Drop a CSV → it is copied to the project as `original.csv`, sniffed (encoding, delimiter, quote, header), loaded into DuckDB `raw` with progress, and every failure produces a helpful, actionable message.

## Scope
**In:** drag-and-drop + file picker, sniffing, preview-before-import dialog (only shown when detection confidence is low or user opts in), progress for large files, malformed rows report, empty file, header-only file, duplicate/blank column names, very wide files, BOM handling, row-count summary.
**Out:** type semantics (07), re-import replay (12), Excel/Parquet (28).

## Library research
| Area | Candidates | Decision |
|---|---|---|
| CSV parsing/loading | **DuckDB `read_csv` with auto-detect sniffer** (MIT) · Polars `scan_csv` (MIT) · pandas `read_csv` + `csv.Sniffer` | **DuckDB `read_csv`** — sniffs delimiter/quote/header/types, `ignore_errors` + `store_rejects` captures bad rows into a rejects table, loads straight into the store (no copy through pandas). Polars as fallback reader for edge cases ⏳ verify `store_rejects` API in current DuckDB |
| Encoding detection | **charset-normalizer** (MIT, maintained, used by `requests`) · chardet (LGPL) · cchardet (unmaintained) | **charset-normalizer** on the first ~1 MB; transcode to UTF-8 temp file if not UTF-8 (DuckDB expects UTF-8 ⏳ verify encoding options) |
| Progress | DuckDB `query_progress()` / progress bar API ⏳ · byte-offset estimate | Poll `con.query_progress()` from job thread if available; else staged progress (copy → sniff → load → finalize) |

## Technical design
- `POST /projects/{id}/import` `{path, options?}` → job id. Steps: validate (exists, size, not empty) → copy to `original.csv` (+ set read-only) → detect encoding → sniff (`sniff_csv()`) → load `raw` → collect rejects → compute row/col counts → write `columns` rows (names normalised) → emit `import.completed`.
- `POST /import/preview` `{path}` → sniff result + first 50 rows + warnings (no write).
- Column name hygiene: trim, empty → `column_7`, duplicates → `price`, `price_2` (original names stored for display/mapping).
- Error catalogue (`engine/errors.py`) with codes + user messages + suggested fix, e.g. `IMPORT_EMPTY_FILE`, `IMPORT_HEADER_ONLY`, `IMPORT_BINARY_FILE` ("This looks like an Excel file — Excel import is coming; save as CSV for now"), `IMPORT_RAGGED_ROWS` ("312 rows had the wrong number of fields — imported the rest; view skipped rows").
- Frontend: `ImportDropzone` (Tauri drag-drop overlay across the whole workspace), `ImportPreviewDialog` (delimiter/encoding/header overrides), progress toast + status bar progress, `RejectedRowsDrawer`.

## Tasks
1. Build a **torture-test corpus** in `backend/tests/fixtures/csv/`: UTF-8 BOM, UTF-16, Windows-1252 with accents, semicolon + decimal comma, tab, pipe, quoted newlines, ragged rows, empty, header-only, duplicate headers, 1,000 columns, 50 MB generated file.
2. Import service + job integration + rejects capture.
3. Preview endpoint + dialog with overrides.
4. Error catalogue + UI mapping.
5. Hook sample/template project creation to run import automatically.
6. Benchmark: 50 MB / 500k rows on target laptop.

## Acceptance criteria & tests
- Every corpus file either imports correctly or fails with its specific friendly message (parametrised pytest).
- 50 MB file imports in < 5 s on the i5-1335U with visible progress; UI stays responsive.
- `original.csv` byte-identical to the dropped file (hash check) and read-only.
- Rejected rows viewable with line numbers and reason.

## Dependencies
Phases 03, 05.
