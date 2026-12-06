# Phase 22 — Report Tab: Export PDF, Slides, Notebook

**Ratings:** Complexity 3/5 · Risk Medium (rendering Vega-Lite charts to images offline in the sidecar; PDF layout quality) · Effort 3 days · Priority Should-have

## Goal
Compose a report from project content (summary, profile highlights, cleaning steps, charts, dashboard, model results, AI insights, notes) and export as PDF, PowerPoint slides, or a runnable Python notebook that reproduces the analysis.

## Scope
**In:** report builder (ordered sections, toggle blocks, add text/markdown notes, AI-drafted executive summary with approval), live preview, export PDF / PPTX / IPYNB (+ HTML), app name/logo and export metadata from `app.config.json`, saved report definitions.
**Out:** scheduled exports, emailing, custom themes beyond light/dark + accent.

## Library research
| Need | Candidates | Decision |
|---|---|---|
| Chart → PNG/SVG offline | **vl-convert-python** (BSD-3, Rust-based Vega-Lite → SVG/PNG/PDF, no browser/Node) ⏳ verify · Altair `save` (uses vl-convert) · headless browser | **vl-convert-python** — offline, bundled native wheel, no Chromium |
| PDF | **ReportLab** (BSD, pure Python, flowing layouts) · fpdf2 (LGPL, simple; Windows font-path care ✅) · WeasyPrint (needs GTK/Pango on Windows ✗) · Typst via Python (less verified ✅) | **ReportLab (Platypus)** — no system deps, flows tables across pages ✅. Alternative to evaluate: render report HTML in the WebView and use Tauri/WebView2 print-to-PDF ⏳ (best visual fidelity with zero extra deps — spike both, choose by fidelity) |
| Slides | **python-pptx** (MIT) | De-facto standard; editable output |
| Notebook | **nbformat** (BSD) | Official Jupyter format library |
| Markdown in reports | **markdown-it-py** (MIT) | For notes rendering in PDF/HTML |

## Technical design
- `engine/report/`: `model.py` (report definition: blocks with refs to charts/profile/model), `render_pdf.py`, `render_pptx.py`, `render_ipynb.py`, `render_html.py`, `assets.py` (chart images via vl-convert at 2× DPI).
- Notebook generation: code cells that load `original.csv` with pandas/duckdb, replay cleaning steps as SQL (from Phase 11 compiled SQL), recreate charts with Altair, retrain model with sklearn pipeline — so it's reproducible outside the app.
- `reports(id, name, definition_json, updated_at)`; `POST /projects/{id}/reports/{rid}/export` `{format}` → job → file saved via Tauri save dialog path.
- Frontend `features/report/`: `ReportBuilder` (drag-sortable blocks with dnd-kit (MIT)), `ReportPreview` (HTML), `ExportMenu`.

## Tasks
1. Spike: vl-convert in PyInstaller build; WebView2 print-to-PDF vs ReportLab fidelity → decide.
2. Report model + builder UI.
3. Renderers (PDF, PPTX, IPYNB, HTML) + golden-file tests (structure checks, notebook executes via `nbclient` in CI).
4. Export metadata/name from config.

## Acceptance criteria & tests
- Housing report exports to all three formats offline; PDF looks professional (cover, TOC, charts crisp).
- Exported notebook runs top-to-bottom in a fresh Python env and reproduces key numbers.
- Changing app name in config changes report footer/metadata.

## Dependencies
Phases 17, 18, 20 (uses whatever exists; blocks for missing features hidden).
