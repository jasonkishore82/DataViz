# Phase 24 — Resilience: Autosave Audit, Crash Recovery, Backups, Logs

**Ratings:** Complexity 3/5 · Risk Medium (consistent backups of open SQLite/DuckDB files; recovering from partial writes) · Effort 2–3 days · Priority Must-have

## Goal
Nothing is ever lost: verify autosave everywhere, recover cleanly after crashes or power loss, run automatic backups on a schedule, export/restore full backups, and provide logs and maintenance tools (clear cache, reset app).

## Scope
**In:** autosave audit (every user-visible state change persisted ≤ 1 s), SQLite WAL mode + DuckDB checkpointing, crash detection (dirty-shutdown marker) → recovery dialog, sidecar crash → auto-restart once + error screen with "Send report"/"Open logs", backup service (Settings → Backup: schedule daily/weekly, retention N, location), export project/all as `.zip` (`<name>.<ext>` archive), restore with preview, Settings → Advanced: open logs folder, log level, clear cache, reset app (with typed confirmation), integrity check (`PRAGMA integrity_check`, DuckDB checks).
**Out:** cloud backup (Phase 30).

## Library research
| Need | Candidates | Decision |
|---|---|---|
| SQLite online backup | Python `sqlite3.Connection.backup()` (stdlib) | Built-in, consistent hot backup |
| DuckDB backup | `EXPORT DATABASE` / `CHECKPOINT` then copy; or rebuild from `original.csv` + steps | **CHECKPOINT + file copy while holding writer lock**; note: `data.duckdb` is reproducible from original + steps, so backups may optionally exclude it to save space |
| Scheduling | **APScheduler** (MIT) ⏳ · simple asyncio loop | **Simple asyncio scheduler** (check on startup + hourly tick) — APScheduler overkill for one job |
| Logging | stdlib `logging` + **structlog** (MIT/Apache) ⏳ · loguru (MIT) | **stdlib logging with JSON formatter + rotating files** (no extra dep); Rust side `tauri-plugin-log` (official) |
| Zip | stdlib `zipfile` | Built-in |

## Technical design
- `engine/backup/`: `service.py`, `scheduler.py`, `archive.py` (manifest.json with app version/schema versions; refuses restore from newer schema).
- Endpoints: `POST /backups` · `GET /backups` · `POST /backups/{id}/restore` (to new location by default) · `POST /projects/{id}/export` · `POST /import-archive`.
- Dirty-shutdown marker in `app_state`; on startup if set → check open projects' integrity → recovery dialog listing actions.
- Logs: `%APPDATA%/<appId>/logs/{app,backend}.log`, rotation 5×5 MB, secrets redaction filter (API keys pattern, tokens).

## Tasks
1. Autosave audit checklist across all features + fixes.
2. WAL/checkpoint config; dirty-shutdown detection + recovery dialog.
3. Backup service + scheduler + UI; export/restore archives.
4. Advanced settings tools; log redaction tests.
5. Chaos tests: kill sidecar mid-import/mid-step/mid-train → restart → consistent state.

## Acceptance criteria & tests
- Killing the app at random points (scripted 20 iterations) never corrupts a project; at most the in-flight operation is lost and reported.
- Scheduled backup runs and prunes to retention; restore yields an identical project (hash compare of SQLite logical dump + CSV).
- Logs never contain API keys or session tokens (test).

## Dependencies
Phases 03, 11 (and all feature phases for the autosave audit).
