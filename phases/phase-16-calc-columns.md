# Phase 16 — Calculated Columns, Column Groups & Data Dictionary

**Ratings:** Complexity 3/5 · Risk Medium (safe formula evaluation; plain-English → formula accuracy) · Effort 2–3 days · Priority Should-have

## Goal
Users add calculated columns via a formula (`price / area_sqft`) or plain English ("price per square foot"); columns are auto-grouped (price, location, size, date…); an AI-drafted, user-editable data dictionary documents every column.

## Scope
**In:** formula language (spreadsheet-like expressions mapped to a safe DuckDB SQL subset), formula editor with autocomplete + live preview + error messages, English → formula via AI (shows formula for approval), `derive` clean step (so calculated columns are part of the replayable pipeline), column groups (auto-tag + manual), data dictionary table (description, unit, source, example values; AI draft respecting privacy), dictionary used by AI context.
**Out:** window/aggregate formulas across rows beyond simple ones (later), cross-table formulas (28).

## Library research
| Candidate | Licence | Assessment |
|---|---|---|
| **sqlglot** (MIT, already used) | Parse user expression as a SQL *expression*, walk AST, allow-list functions/operators/columns → compile to DuckDB | Reuses existing dep, safe, gives precise error positions |
| `formulas` / `pycel` (Excel formula engines) | EUPL/GPL ⏳ | Excel semantics, row-by-row Python evaluation — slow & licence friction |
| `simpleeval` (MIT) | Python expression eval row-by-row | Slow on 500k rows; not SQL-native |

**Decision:** **sqlglot-validated expression subset** compiled to SQL. Provide friendly function aliases (`IF`, `ROUND`, `YEAR`, `CONCAT`, `LOWER`, `DATEDIFF`) mapped to DuckDB equivalents. Editor: **CodeMirror 6** (already chosen) with custom completion of column names/functions.

Column grouping: rule-based tagging from semantic types + name tokens (custom, small) with optional AI refinement — no suitable library exists for this UX.

## Technical design
- Op `derive {name, expression, source: formula|english, english_prompt?}` in Phase 11 catalogue.
- `POST /projects/{id}/formula/validate` → `{ok, sql, output_type, errors[{pos,msg}], preview[]}`.
- `POST /projects/{id}/formula/from-english` → AI returns expression → same validation → proposal (Phase 15 flow).
- `columns.group`, `columns.semantic_tags`, `columns.description`, `columns.unit` fields (exist since Phase 03).
- `POST /projects/{id}/dictionary/draft` (AI, background job) · `PATCH /columns/{name}` for edits · `GET /projects/{id}/dictionary/export` (Markdown/CSV).
- Frontend: `CalculatedColumnDialog` (Formula | Plain English tabs), `ColumnGroupsSidebar` (collapsible groups in left sidebar / grid header colour bands), `DataDictionaryView` (editable table in Data tab sub-view).

## Tasks
1. Expression validator/compiler + function alias map + tests (incl. injection attempts like `1); DROP TABLE`).
2. Formula dialog with autocomplete and live preview.
3. English → formula via AI + approval.
4. Auto-grouping rules + UI.
5. Dictionary draft job + editor + export; feed descriptions into AI context.

## Acceptance criteria & tests
- `price / area_sqft` creates `price_per_sqft`, replayable, undoable, survives re-import.
- "price per square foot" (English) → shows formula → apply.
- Invalid formula shows pointed error ("Unknown column `prce` — did you mean `price`?").
- Housing columns auto-grouped into Price, Location, Size, Date, Other; dictionary drafted for all columns and editable.

## Dependencies
Phases 11, 15.
