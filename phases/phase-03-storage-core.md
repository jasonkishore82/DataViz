# Phase 03 — Storage Core & Projects API

**Ratings:** Complexity 3/5 · Risk Medium (schema migrations across versions; DuckDB single-writer file locks) · Effort 2–3 days · Priority Must-have

## Goal
Implement the persistence layer: global SQLite (recent projects, settings), per-project folder (`original.csv`, `data.duckdb`, `project.sqlite`), migrations, a repository layer, the job system for long tasks, and the projects REST API.

## Scope
**In:** storage locator, global + project SQLite schemas with migrations, DuckDB connection manager, projects CRUD (create/open/close/rename/duplicate/trash/restore/delete-forever), job runner + SSE progress, op log table (for undo/activity later), autosave semantics (every write is immediately committed).
**Out:** CSV import (06), UI (05).

## Library research
| Area | Candidates | Decision |
|---|---|---|
| SQLite access | **SQLAlchemy 2 Core** (MIT) · SQLModel (MIT, Pydantic+SA) · raw `sqlite3` | **SQLAlchemy 2 (ORM-light)** + Pydantic v2 DTOs. SQLModel is convenient but lags SA releases ⏳; SA gives a clean path to PostgreSQL later (Phase 30) |
| Migrations | **Alembic** (MIT) · yoyo-migrations · hand-rolled `user_version` | **Alembic** with two migration trees (global, project); runs on open, backup before migrate |
| Analytical store | **DuckDB** (MIT) | Decided by stack ⏳ verify current version + Windows wheel |
| Job progress transport | SSE via `sse-starlette` (BSD) · WebSockets | **SSE** — one-way progress, simple, auto-reconnect; WebSockets unnecessary |
| Background execution | `asyncio` + thread pool · Celery/RQ (overkill) | **In-process `ThreadPoolExecutor`** with cancel tokens |

## Technical design

### Paths (from `StorageLocator`)
- Global: `%APPDATA%/<appId>/global.sqlite`, `logs/`, `backups/`, `cache/`
- Projects default root: `Documents/<projectsFolderName>/` (configurable in Settings → Data)
- Trash: `<projects root>/.trash/<project-id>/` (moved, not deleted; purged after 30 days, configurable)

### Project folder
```
<Project Name>/
  original.csv        copied on import, set read-only attribute
  data.duckdb         tables: raw, current (materialized), cache_*
  project.sqlite      metadata (below)
  project.json        {id, name, createdAt, schemaVersion, appVersion} — human-readable marker
```

### Global SQLite tables
`projects(id, name, path, created_at, opened_at, pinned, status[active|trashed], trashed_at, template, owner_id NULL)`
`settings(key, value_json, updated_at)` · `notifications(id, kind, title, body, created_at, read)` · `app_state(key, value_json)` (last project, window size)

### Project SQLite tables (created now, filled by later phases)
`meta` · `columns(name, ordinal, detected_type, override_type, semantic_tags, description, group)` · `steps(id, seq, op_json, enabled, created_at, source[user|ai|recipe])` · `step_cursor` · `op_log(id, ts, kind, payload_json, inverse_json, actor)` · `charts` · `dashboards` · `chat_threads` · `chat_messages` · `models` · `reports` · `project_settings` · `ui_state` (tab, scroll, panel widths)

### DuckDB connection manager
- One read-write connection per open project held by the backend process (DuckDB allows one writer process); read cursors via `con.cursor()`.
- Opening a project already opened by another app instance → friendly "already open" error (single-instance plugin in Phase 23 avoids this mostly).

### API (`/api/v1`)
`GET/POST /projects` · `GET/PATCH/DELETE /projects/{id}` (DELETE = trash) · `POST /projects/{id}/restore` · `POST /projects/{id}/duplicate` · `DELETE /projects/{id}/purge` · `POST /projects/{id}/open` · `POST /projects/{id}/close`
`GET /jobs/{id}` · `GET /jobs/{id}/events` (SSE) · `POST /jobs/{id}/cancel`
`GET/PUT /settings/{key}` · `GET/PUT /app-state`

## Tasks
1. `StorageLocator`, SA engines, Alembic setup (global + project trees).
2. Repositories (`ProjectRepo`, `SettingsRepo`…) behind Protocol interfaces.
3. Projects service: create (folder + DBs), duplicate (copy folder, new id), trash/restore/purge, rename (folder rename + DB update, handles name collisions).
4. Job runner + SSE endpoint + cancellation.
5. Pydantic schemas, OpenAPI → generate TS client (`openapi-typescript` + `openapi-fetch`, ⏳ verify) into `src/lib/api/`.
6. Tests: pytest with tmp dirs for every endpoint; migration up from empty; concurrent job progress.

## Acceptance criteria & tests
- Create → restart app → project listed with same data.
- Duplicate yields an independent copy; trash moves folder; restore returns it; purge deletes.
- Renaming to an existing name → validation error, no partial state.
- Job emits ≥ 3 progress events over SSE and can be cancelled.
- Migrations: fresh DB and DB from previous schema version both upgrade; backup file written before migrating.

## Dependencies
Phase 02.
