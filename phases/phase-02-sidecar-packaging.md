# Phase 02 — Sidecar Packaging Spike (prove it early)

**Ratings:** Complexity 4/5 · Risk **High** (orphaned Python processes, PyInstaller hidden imports for DuckDB/scikit-learn, antivirus false positives, slow startup) · Effort 3–4 days · Priority Must-have

## Goal
Prove, end to end on Windows, that a PyInstaller-built FastAPI backend ships inside a Tauri 2 installer, starts with the app on a random localhost port with a per-session token, is reachable only by our frontend, and **always** dies with the app — including on crash or forced kill. Include the heavy dependencies (DuckDB, Polars, scikit-learn) now so packaging surprises surface early.

## Scope
**In:** FastAPI hello + `/health`, token auth, random port, readiness handshake, Rust lifecycle manager, Windows Job Object, parent-death watchdog, PyInstaller build script, Tauri `externalBin`/resources config, NSIS installer build, startup timing, logs.
**Out:** real features; auto-update (Phase 27); signing (Phase 27).

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Python bundler | **PyInstaller** (GPL w/ bootloader exception → OK for any licence) · Nuitka (Apache-2.0; smaller/faster runtime but 5–15 min builds ✅) · cx_Freeze | **PyInstaller, `--onedir` mode** as default. Onefile unpacks on every launch (~150 ms vs ~36 ms on a trivial app ✅, much worse with scikit-learn) and the onefile *launcher* PID is not the Python process, which causes orphans ✅. Benchmark Nuitka as fallback if bundle > 250 MB or cold start > 3 s |
| Tauri integration | `tauri-plugin-shell` sidecar (`externalBin`) · spawn onedir exe from `resources` via `std::process::Command` | ⏳ Spike both: `externalBin` expects a single file; onedir needs the folder in `bundle.resources` and spawning by path. Choose the one that survives NSIS reinstall (known issue: sidecar not replaced on reinstall when still running ✅ → kill in NSIS pre-install hook) |
| Process-tree cleanup | Windows **Job Object** with `KILL_ON_JOB_CLOSE` (via `windows`/`win32job` crate) · `taskkill /T /F` | **Job Object** (kernel guarantees cleanup even if Tauri crashes) + `taskkill /T` fallback on graceful exit |
| ASGI server | uvicorn (BSD) · hypercorn | **uvicorn**, programmatic `uvicorn.Server(config)`, no reloader in prod (reloader shutdown bugs on Windows ✅) |

## Technical design

### Startup handshake
1. Rust generates a 256-bit token (`rand`), picks no port; spawns sidecar with env `APP_SESSION_TOKEN`, `APP_PARENT_PID`, `APP_DATA_DIR` (token in env, **not** argv — argv is visible in Task Manager).
2. Python binds `127.0.0.1:0`, prints one JSON line to stdout: `{"event":"ready","port":53123,"pid":...}`.
3. Rust reads stdout, stores port, emits Tauri event `backend://ready` with `{port}`; frontend fetches token via a Tauri command (`get_backend_info`) — never in the URL.
4. All HTTP requests carry `Authorization: Bearer <token>`; middleware rejects others (401). CORS allows only the Tauri origin (`http://tauri.localhost`, `tauri://localhost`, Vite dev origin in dev).
5. Watchdog thread in Python polls `APP_PARENT_PID` every 2 s (`psutil.pid_exists`) → exits if parent gone.
6. On app exit (`RunEvent::ExitRequested`): POST `/api/v1/shutdown` (graceful, 3 s) → kill tree → Job Object closes anyway.

### Files
- `backend/engine/main.py` (entry), `engine/server.py` (uvicorn runner), `engine/security.py` (token middleware), `engine/api/health.py`.
- `backend/engine.spec` (PyInstaller spec; hidden imports & data files: `app.config.json`, DuckDB extensions if any, sklearn data).
- `scripts/build-sidecar.ps1` → builds to `src-tauri/binaries/` with target-triple suffix (`engine-x86_64-pc-windows-msvc.exe`) or `resources/engine/` for onedir.
- `src-tauri/src/sidecar.rs` (spawn, job object, readiness, restart-once policy), `commands.rs` (`get_backend_info`).
- Dev mode: Rust can instead run `uv run python -m engine` (flag `APP_BACKEND_DEV=1`) for hot reload.

### Endpoints
`GET /api/v1/health` → `{status, version, appName, uptime}` · `POST /api/v1/shutdown`

## Tasks
1. Minimal FastAPI app + token middleware + ready line + watchdog; pytest for auth (401 without token, 200 with).
2. Import DuckDB, Polars, scikit-learn, pandas in a `/api/v1/selftest` endpoint (runs a tiny query + fit) to force real bundling.
3. PyInstaller spec, onedir build; measure size + cold start.
4. Rust `sidecar.rs`: spawn, Job Object, readiness timeout (20 s) with user-friendly error screen, log piping to `%APPDATA%/<appId>/logs/backend.log`.
5. Frontend splash → waits for `backend://ready` → shows health JSON.
6. `tauri build` NSIS installer; install on a clean Windows user profile (or Windows Sandbox); verify.
7. Kill tests: close window, `taskkill /F` the Tauri process, crash Rust (debug command `panic`) → no `engine.exe` remains.
8. Scan installer with Windows Defender; note any false positives (mitigation: onedir, no UPX, later signing).
9. Document results (size, timings, gotchas) in this file.

## Acceptance criteria & tests
- Installer installs, launches, splash → "Backend ready" in < 3 s cold (target; record actual).
- Requests without token → 401; port bound to 127.0.0.1 only (`netstat` check).
- After each of: normal close, force-kill of the app, simulated panic → `Get-Process engine` returns nothing within 3 s.
- Reinstall/upgrade while app running → installer closes sidecar and replaces it.
- `/selftest` passes in the packaged build (proves DuckDB/Polars/sklearn bundle).
- Name in installer + window title + `/health.appName` come from `app.config.json`.

## Dependencies
Phase 01.
