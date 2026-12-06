# Phase 18 — Auto Dashboard, Segment Compare & "Explain This"

**Ratings:** Complexity 3/5 · Risk Medium (choosing genuinely useful charts automatically; explanation accuracy) · Effort 3 days · Priority Should-have

## Goal
On import, generate a sensible starter dashboard automatically; let users compare segments side by side (e.g. two cities); click any chart or number for a plain-language explanation.

## Scope
**In:** chart recommendation engine (rules from semantic types + profile: KPIs, distributions of key measures, top categories, time trends, strongest correlations vs likely target), dashboard grid (drag/resize tiles, add saved charts, KPI tiles), segment compare view (pick a dimension + 2–4 values → mirrored KPIs and charts, difference highlighting), "Explain this" on charts/KPIs/profile cards (AI with privacy-aware aggregated context; deterministic fallback text when AI unavailable).
**Out:** dashboard sharing/publishing.

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Chart recommendation | **Draco** (BSD, constraint-based Vega-Lite recommender ⏳ maintenance) · CompassQL (archived) · Lux (Apache, archived ⏳) · custom rules | **Custom rules** (~20 heuristics) informed by Draco/Voyager research; Draco 2 evaluated at phase start — adopt if maintained and lightweight (it requires clingo solver → packaging cost) |
| Dashboard grid | **react-grid-layout** (MIT) · gridstack.js (MIT) · dnd-kit (custom) | **react-grid-layout** — mature, responsive breakpoints, serialisable layouts ⏳ verify React 19 support |
| Rendering | **Vega-Lite via react-vega** (BSD) | Consistent with GW output; follow `dataviz` skill palette rules |

## Technical design
- `engine/viz/recommend.py` → list of chart specs with titles + rationale; target guess = most "valuable" numeric (name hints like price/amount/revenue, or user-chosen).
- Dashboards table: `dashboards(id, name, layout_json, tiles_json, auto_generated, created_at)`.
- `POST /projects/{id}/dashboards/auto` (on import job completion) · CRUD endpoints.
- Compare: `POST /projects/{id}/compare` `{dimension, values[], measures[]}` → KPIs per segment + chart specs; difference significance hints (e.g. Mann-Whitney via scipy) phrased plainly.
- Explain: `POST /projects/{id}/explain` `{target: {kind: chart|kpi|issue, ref}}` → builds aggregated facts (chart data summary, trend, outliers) → LLM narrative; fallback template sentences.
- Frontend: `Dashboard.tsx` (react-grid-layout), `KpiTile`, `CompareView` (split panes), `ExplainPopover` (✨ button on every chart/KPI header).

## Tasks
1. Recommendation rules + tests on housing (expects: price distribution, price by city, price vs area scatter, sales over time, bedrooms counts).
2. Dashboard CRUD + grid UI + add-from-gallery.
3. Compare view + stats.
4. Explain endpoint + popover + fallback.

## Acceptance criteria & tests
- Importing housing produces a 6–8 tile dashboard without user action.
- Compare "City A vs City B" shows side-by-side KPIs and charts with differences highlighted.
- Explain on "price by city" yields a correct, specific statement (numbers match data).

## Dependencies
Phases 10, 14, 17.
