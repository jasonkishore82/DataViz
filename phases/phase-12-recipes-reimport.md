# Phase 12 — Cleaning Recipes & Re-import Replay

**Ratings:** Complexity 3/5 · Risk Medium (schema drift — renamed/missing/new columns in the newer CSV) · Effort 2 days · Priority Should-have

## Goal
Save the step list as a reusable **recipe**, apply recipes to other projects, and re-import a newer version of the CSV into the same project, replaying all steps with a clear compatibility report.

## Scope
**In:** save/apply/rename/delete recipes (global library, stored in global SQLite + exportable `.recipe.json`); re-import flow: drop a new CSV on an existing project → schema comparison → column mapping dialog for renamed columns → replay → report (steps OK / skipped / failed, row-count delta); previous originals archived (`originals/2026-12-06T…csv`), never modified.
**Out:** scheduled/automatic refresh; database sources (28).

## Library research
No dedicated library exists for "replayable cleaning recipes with drift handling" outside heavyweight ETL tools (dbt, Airbyte — server-oriented, wrong fit). Recipes are serialised Phase 11 steps → **custom**, small. Column-rename suggestions use **RapidFuzz** (MIT, already a dependency). Recipe file validation reuses the Pydantic step schemas + a `recipeVersion` field.

## Technical design
- Tables: global `recipes(id, name, description, steps_json, source_schema_json, created_at, updated_at)`.
- `POST /recipes` (from project) · `GET /recipes` · `POST /projects/{id}/recipes/{rid}/apply` (dry-run first → report) · `GET /recipes/{rid}/export` · `POST /recipes/import`.
- Re-import: `POST /projects/{id}/reimport` `{path}` → job: import into `raw_next` → compare schemas (added/removed/type-changed columns; fuzzy rename candidates) → if mapping needed, return `needs_mapping` → `POST …/reimport/{job}/confirm {mapping}` → swap `raw` ← `raw_next`, archive previous original, replay steps, store report in `op_log`.
- Steps that reference missing columns are skipped (not deleted) and flagged.
- UI: `RecipeLibrary` dialog, `ApplyRecipeReport`, `ReimportWizard` (compare → map → result).

## Tasks
1. Recipe CRUD + export/import + tests.
2. Schema diff + rename suggestions + tests on drifted fixtures.
3. Re-import job with archive + replay + report.
4. UI wizard and reports.

## Acceptance criteria & tests
- Re-import a housing file with 500 new rows and one renamed column → mapping suggested → steps replay → row count increases; report lists everything.
- Recipe exported from project A applies to project B with same schema; with a missing column, report shows skipped step, nothing crashes.
- All original files preserved, byte-identical.

## Dependencies
Phase 11.
