# Phase 17 — Visualize: Drag-and-Drop Chart Builder

**Ratings:** Complexity 3/5 · Risk Medium (Graphic Walker integration: theming, server-side computation against DuckDB, persisting specs) · Effort 3 days · Priority Must-have

## Goal
A Tableau-like drag-and-drop chart builder over the project's data, with saved charts, theming that matches the app, and computation pushed to DuckDB so it stays fast.

## Scope
**In:** embed Graphic Walker; field list from our column metadata (semantic types → dimension/measure, groups); computation callback → backend DuckDB; save/rename/duplicate/delete charts; chart gallery; light/dark theme sync; export chart PNG/SVG; `create_chart` AI tool wiring (Phase 15).
**Out:** auto dashboard, compare, explain (18); maps (19).

## Library research
| Candidate | Licence | Status | Assessment |
|---|---|---|---|
| **Graphic Walker** (`@kanaries/graphic-walker`) | Apache-2.0 ✅ | Active ⏳ verify latest version (wrappers reference 0.4.x ✅) | "Open-source alternative to Tableau", Vega-Lite based ✅; supports custom computation (server-side) ⏳ verify API; React component |
| Perspective (FINOS) | Apache-2.0 | Active | Powerful pivot/viz, WASM engine; less Tableau-like shelf UX; heavier |
| Custom builder on Vega-Lite (`react-vega`) | BSD | — | Months of work to reach GW's UX |
| Superset/Metabase embeds | Apache/AGPL | Server apps | Wrong architecture |

**Decision:** **Graphic Walker** with server-side computation. Reason: matches Tableau shelf UX out-of-the-box, Apache-2.0, Vega-Lite output aligns with our other charts. Risks to check at phase start: bundle size, React 19 compatibility, theming hooks, spec export/import stability across versions (we store GW spec + our own version tag and migrate if needed).

## Technical design
- `features/visualize/ChartBuilder.tsx` wraps `<GraphicWalker computation={duckdbComputation} fields={fields} chart={savedSpec} appearance={theme} />`.
- `duckdbComputation(payload)` → `POST /projects/{id}/viz/compute` — backend translates GW's computation payload (filters, aggregations, bins) into DuckDB SQL ⏳ (check whether GW provides a SQL-generation helper / `@kanaries/gw-dsl-parser`; prefer that over custom translation).
- Charts table: `charts(id, name, kind[gw|vegalite|map], spec_json, gw_version, thumbnail_png, created_at, updated_at, source)`.
- `GET/POST /projects/{id}/charts` · `PATCH/DELETE /charts/{cid}` · `POST /charts/{cid}/duplicate`.
- Thumbnails rendered client-side (Vega view `toImageURL`) on save.
- Gallery view `ChartGallery.tsx` (cards with thumbnails, search).

## Tasks
1. Spike GW in our shell: React 19, Tailwind interplay (CSS isolation), dark mode.
2. Implement computation endpoint (or DSL parser) + tests comparing to client-side computation results.
3. Field mapping from semantic types; groups as folders.
4. Save/load/gallery; autosave edits debounced.
5. Wire AI `create_chart` tool → creates draft chart spec and opens it.

## Acceptance criteria & tests
- Drag `city` to X and `price` (mean) to Y → bar chart in < 300 ms on 500k rows.
- Saved charts reopen identically after restart; theme switches without reload.
- "Create a chart of average price by bedrooms" in chat → chart appears in Visualize (with Undo).

## Dependencies
Phases 08, 11 (data), 15 (tool wiring).
