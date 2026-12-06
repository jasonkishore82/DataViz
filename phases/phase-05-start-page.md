# Phase 05 — Start Page & Project Management

**Ratings:** Complexity 2/5 · Risk Low (edge cases in trash/restore and name collisions) · Effort 2 days · Priority Must-have

## Goal
A polished start page: big "+ Start project", recent projects with search/rename/duplicate/delete (trash + restore), templates (Housing Prices) and a ready-made sample project. Includes the sample housing CSV shipped with the app.

## Scope
**In:** start page UI, project cards/list toggle, search, context menu actions, trash view with restore/purge, "New project" dialog (name + optional CSV drop — import wiring completed in Phase 06), templates gallery, sample project creation, sample `housing.csv` generation.
**Out:** onboarding tour and Ollama detection (Phases 13, 25) — the start page reserves their slots.

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Relative dates ("opened 2 h ago") | **date-fns** (MIT) · dayjs (MIT) · `Intl.RelativeTimeFormat` (built-in) | **Intl.RelativeTimeFormat + date-fns** for formatting — date-fns tree-shakes; reused for date handling elsewhere |
| Fuzzy search of projects | **cmdk** built-in filtering · Fuse.js (Apache-2.0) | **Fuse.js** for the start-page search (typo tolerant), cmdk later for palette |
| Drag & drop files | Tauri `onDragDropEvent` (native, gives file paths) · react-dropzone (browser File objects) | **Tauri native drag-drop** — gives real paths so backend reads file directly (no copying bytes through the WebView) |
| Sample data | Generate a synthetic dataset with a seeded Python script (Faker MIT / numpy) vs public datasets (licence constraints, e.g. Kaggle terms) | **Synthetic, seeded generator** — no licence issues, can embed realistic messiness on purpose (missing values, a PIN-code column, duplicate rows, outliers, a leakage column `price_per_sqft_listed`) to demo every feature |

## Technical design
- `samples/housing.csv` (~5,000 rows): `listing_id, price, area_sqft, bedrooms, bathrooms, city, neighborhood, pin_code, latitude, longitude, year_built, sold_date, property_type, has_garage, condition, agent_notes` with designed quality issues.
- `samples/templates/housing.json` — template manifest: name, description, icon, CSV path, suggested questions, pre-made charts, optional cleaning recipe.
- Backend: `POST /projects` accepts `{name, template?: "housing", sample?: true}`; `GET /templates`.
- Frontend: `features/start/StartPage.tsx`, `ProjectCard.tsx`, `NewProjectDialog.tsx`, `TrashDialog.tsx`, `TemplateGallery.tsx`.
- Delete confirmation uses in-app dialog (never native `confirm`). Undo toast "Moved to trash · Undo".

## Tasks
1. Write `scripts/gen_housing.py` (seeded) → commit generated CSV.
2. Templates API + manifest loader.
3. Start page layout: hero with app name/tagline (from config), primary CTA, recent grid/list, templates row, empty state for first run.
4. Actions: open, rename (inline), duplicate, pin, trash (undo toast), trash dialog (restore / delete forever).
5. Keyboard: Enter opens, F2 renames, Del trashes.
6. Tests: backend template creation; frontend search filtering, rename validation.

## Acceptance criteria & tests
- First launch shows an inviting empty state with "Start project" and "Try sample: Housing Prices".
- Sample project opens with data present (after Phase 06 the import runs automatically; before that, project exists with CSV attached).
- Search finds "hosing" → "Housing" (typo tolerance).
- Trash → restart → restore works; purge removes folder from disk.
- App name/tagline on the start page change when `app.config.json` changes.

## Dependencies
Phases 03, 04.
