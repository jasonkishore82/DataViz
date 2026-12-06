# Phase 11 — Clean Engine: Steps, Undo/Redo, Replay

**Ratings:** Complexity 4/5 · Risk **High** (correctness of replay; undo semantics when steps depend on each other; performance of re-materialising) · Effort 3–4 days · Priority Must-have

## Goal
A declarative, reversible cleaning pipeline: every change is a step in an ordered list, compiled to DuckDB SQL over `raw`, producing `current`. Steps can be undone/redone, disabled, reordered (when safe), edited and replayed. One-click fixes from the Profile issues create steps. The original CSV is never touched.

## Scope
**In:** step operation catalogue v1 — `rename`, `drop_columns`, `cast`, `fill_missing` (value/mean/median/mode/ffill), `drop_missing_rows`, `drop_duplicates`, `trim_whitespace`, `change_case`, `replace_values`, `map_categories`, `filter_rows`, `clip_outliers`, `remove_outliers`, `parse_dates`, `split_column`, `standardise_categories` (fuzzy merge "NYC"/"New York"), `derive` (reserved for Phase 16). Step list UI with preview diff (before/after sample + affected row count), undo/redo (Ctrl+Z / Ctrl+Y), disable/enable, delete, edit params, global op log integration.
**Out:** saved recipes and re-import (12); AI-proposed steps (15) — but the API is designed for them (`source: ai`).

## Library research
| Candidate | Licence | Notes |
|---|---|---|
| **Custom op catalogue → DuckDB SQL** | — | Full control, transparent SQL (shown to user, aids "show the code") |
| **Ibis** (Apache-2.0) | Active ⏳ | Dataframe API compiling to DuckDB SQL; could express ops portably (future Postgres) but adds a large dependency and indirection |
| **sqlglot** (MIT) | Active ⏳ | SQL parser/builder/transpiler — build ASTs safely, validate, pretty-print, transpile to other dialects later |
| OpenRefine-style libs / `pyjanitor` (MIT) | pandas-based | Wrong execution model (pandas copies) |

**Decision:** **Custom op catalogue, each op emits a `sqlglot` expression** compiled to DuckDB SQL. Reason: no library offers an undoable, serialisable step model with previews; sqlglot gives safe SQL construction (no string concatenation) and future dialect portability. Fuzzy category merging uses **RapidFuzz** (MIT) for suggestions.

## Technical design
- Step JSON: `{id, op, params, enabled, source, created_at, note}`; validated by Pydantic discriminated union per op.
- Compilation: steps → chain of CTEs `s0 AS (SELECT * FROM raw), s1 AS (...)…`; `current` materialised as a table (`CREATE OR REPLACE TABLE current AS …`) after each change; for speed, cache checkpoint tables every N steps (`ckpt_k`) so editing step 40 replays from step 30.
- Undo/redo: `step_cursor` points to last applied step; undo moves cursor back (step kept, greyed); new step after undo truncates redo tail (standard editor semantics). All step mutations recorded in `op_log` with inverse for Activity (Phase 23).
- Validation on edit/reorder: each step declares `requires_columns`/`produces_columns`; reorder or delete that breaks a later step → warning listing broken steps; user can disable them.
- Preview: `POST /projects/{id}/steps/preview` `{op, params}` → affected rows count + 20-row before/after sample, without committing.
- API: `GET/POST /projects/{id}/steps` · `PATCH/DELETE /steps/{sid}` · `POST /steps/reorder` · `POST /steps/undo` · `POST /steps/redo` · `GET /steps/sql` (full compiled SQL).
- Frontend `features/clean/`: `IssuesFixList` (one-click fixes from Profile), `StepList` (drag to reorder, toggle, edit), `StepEditor` (per-op form from schema), `PreviewDiff`, `SqlViewer` (read-only, Monaco? → **CodeMirror 6** (MIT) is lighter ⏳ decide).

## Tasks
1. Op catalogue + Pydantic schemas + sqlglot compilers; unit test each op on fixtures (exact expected output).
2. Pipeline compiler, checkpoints, materialisation; property test: replay(all steps) from scratch == incremental result.
3. Undo/redo/disable/reorder semantics + dependency validation.
4. Preview endpoint.
5. Wire Profile issues → suggested fix op.
6. UI: step list, editors, preview, keyboard shortcuts; status bar "Saving…/Saved".
7. Invalidate profile/badges/charts caches on data version change.

## Acceptance criteria & tests
- Applying 10 fixes on housing sample, restarting, and undoing all returns `current` identical to `raw` (hash compare).
- `original.csv` hash unchanged after any sequence.
- Editing step 2 of 10 recomputes correctly (matches full replay).
- Each step shows its SQL; one-click fix for "duplicates" removes the planted duplicates and the issue disappears from Profile.
- Preview counts match actual applied counts.

## Dependencies
Phases 08, 10.
