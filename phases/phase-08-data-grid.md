# Phase 08 — Data Tab: Grid & Column Inspector

**Ratings:** Complexity 3/5 · Risk Medium (smooth scrolling with server-side paging; sort/filter on 500k rows) · Effort 3 days · Priority Must-have

## Goal
A fast, beautiful virtualised table of `current` data with type icons per column, search, sort and filter, plus a column inspector side panel (stats, distribution mini-chart, detected type with reasons, type override).

## Scope
**In:** virtualised grid (rows + columns), server-side windowed fetching, multi-sort, per-column filters by type (range, multi-select, date range, text contains, is null), global search, column resize/reorder/hide (persisted in `ui_state`), row count of filtered view, copy cells, column inspector with stats + histogram/top-values + type override.
**Out:** calculated columns, groups, dictionary (16); editing cells (not planned — data changes go through cleaning steps).

## Library research
| Candidate | Licence | Notes |
|---|---|---|
| **TanStack Table + TanStack Virtual** | MIT | Headless; ~1.6M weekly downloads ✅; full styling control with shadcn; we implement virtual rows/cols |
| **Glide Data Grid** | MIT ✅ | Canvas-rendered, extremely fast for huge data, but no built-in sort/filter ✅ and canvas styling diverges from shadcn look; ⏳ maintenance to verify |
| AG Grid Community | MIT | Feature-rich; server-side row model is Enterprise-only; heavy |

**Decision:** **TanStack Table + TanStack Virtual** (as the brief suggests). Server-side sort/filter/paging means only ~100 visible rows are ever in the DOM; Glide kept as fallback if DOM perf fails the 60 fps target.

Mini charts in inspector: **Vega-Lite via `react-vega`** (BSD) — same grammar as Graphic Walker (Phase 17) ⏳ verify react-vega maintenance; fallback: small custom SVG bars (trivial).

## Technical design
- `POST /projects/{id}/rows/query` `{offset, limit, sort[], filters[], search}` → `{rows, total}`; filters compiled to parameterised DuckDB SQL (never string-concatenated user input).
- `GET /projects/{id}/columns/{name}/stats` → type-specific stats (numeric: min/max/mean/median/std/quantiles/histogram; categorical: top-k + counts; date: range + by-month counts; text: length stats, samples).
- Frontend `features/data/`: `DataGrid.tsx`, `useWindowedRows.ts` (TanStack Query infinite with page cache keyed by query), `ColumnHeader.tsx` (type icon, sort, filter popover), `ColumnInspector.tsx` (Sheet panel), `TypeBadge.tsx`, `FilterChips.tsx`.
- Type icon map in `lib/typeIcons.ts` (lucide icons: Hash, Calendar, Type, ToggleLeft, MapPin, Fingerprint…).
- Grid state (sort/filter/column widths) persisted to `ui_state` and exposed so AI (Phase 15) can set filters.

## Tasks
1. Rows query endpoint + SQL builder + tests (SQL-injection tests for filter values/column names).
2. Grid with virtual rows/columns, sticky header, row numbers, density from settings.
3. Filters + search + sort UI; chips bar with clear-all.
4. Column inspector with stats and override dropdown (calls Phase 07 API, toast with Undo).
5. Perf test: scroll 500k rows; Vitest for SQL builder mapping on frontend.

## Acceptance criteria & tests
- Housing sample: scrolling feels instant; jumping to row 400,000 loads < 200 ms.
- Sort + filter + search combine correctly (backend tests vs. expected counts).
- Overriding `pin_code` to text shows leading zeros immediately.
- Column widths/sort restored after restart.

## Dependencies
Phases 04, 06, 07.
