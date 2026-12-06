# Phase 01 — Foundation & App Config

**Ratings:** Complexity 2/5 · Risk Low (wrong template choice costs rework) · Effort 1–2 days · Priority Must-have

## Goal
Create the repository skeleton (Tauri 2 + React/TS/Vite + Python backend), the single source of truth for the app's name/branding (`app.config.json`), the rename script, linting/formatting/testing toolchains, and Git — so every later phase starts from a clean, consistent base.

## Scope
**In**
- Evaluate starter templates hands-on; scaffold the repo.
- `app.config.json` + loaders for TS, Python and Rust (build time).
- `npm run rename "New Name"` script.
- `/assets/brand/` with placeholder logo + icon generation (`tauri icon`).
- Tooling: ESLint + Prettier (or Biome), TypeScript strict, Vitest; uv + Ruff + mypy/pyright + pytest; rustfmt + clippy.
- Git init, `.gitignore`, `.editorconfig`, LICENSE (MIT or Apache-2.0 — user to choose), README.
- Minimal GitHub Actions CI: lint + unit tests on Windows runner.

**Out:** sidecar packaging (Phase 02), UI design system (Phase 04).

## Library research

### App template
| Candidate | Licence | Activity | Fit |
|---|---|---|---|
| **fudanglp/tauri-fastapi-full-stack-template** ✅ | ⏳ verify | Created early 2026 | Tauri + FastAPI sidecar + PyInstaller + React/TS + shadcn/ui + TanStack Router + SQLModel — closest match |
| **FabianUB/tether** ✅ | ⏳ verify | ⏳ | React + FastAPI + Tauri for AI/ML apps; aims to hide Rust/Python plumbing |
| `create-tauri-app` (official, react-ts) | MIT/Apache | Official | Clean minimal base; sidecar wiring done by us using Tauri sidecar docs |

**Decision (provisional):** Clone and run both templates in a scratch folder at phase start; adopt **fudanglp's template as a reference** for sidecar build scripts, but scaffold from **official `create-tauri-app` (react-ts)** unless a template's licence is permissive *and* its lifecycle code already handles Windows process-tree kill, token auth and random port. Reason: we need custom security (token via env, Job Object kill) and a name-neutral structure; inheriting a template's opinions (auth pages, Postgres-style models) would add deletions. Final choice + reason recorded here at phase end.

### Tooling
| Area | Choice | Why |
|---|---|---|
| Python env | **uv** | Fast, lockfile (`uv.lock`) with hashes, manages Python version |
| Python lint/format | **Ruff** | One tool, fast |
| Type checking | **pyright** (Py) / `tsc --strict` | Strong typing requirement |
| JS lint/format | **Biome** vs ESLint+Prettier — ⏳ pick at start (Biome = one fast tool; ESLint has richer React-hooks rules) |
| Icons | `tauri icon` CLI | Generates all sizes from one 1024² PNG |

## Technical design

### `app.config.json`
```json
{
  "name": "DataPilot",
  "shortName": "DataPilot",
  "tagline": "Ask your data anything — locally.",
  "appId": "com.datapilot.desktop",
  "version": "0.1.0",
  "dataFolderName": "DataPilot",
  "projectsFolderName": "DataPilot Projects",
  "urls": { "website": "", "repo": "", "issues": "", "updates": "" },
  "brand": { "logo": "assets/brand/logo.svg", "icon": "assets/brand/icon.png", "accent": "#4F46E5" }
}
```

### Where the name is used and how it is read
| Place | Mechanism |
|---|---|
| Window title, start page, About, Settings, toasts | Frontend imports `app.config.json` (Vite JSON import) via `src/lib/appConfig.ts` |
| `tauri.conf.json` (`productName`, `identifier`, `version`, window title) | Patched by `rename` script (Tauri reads it at build time); Rust also reads `app.config.json` via `include_str!` for runtime strings |
| Installer (NSIS) name, shortcuts | From `tauri.conf.json` productName |
| `package.json` name/version, `Cargo.toml` package metadata, `pyproject.toml` description | Patched by `rename` script |
| Python backend (logs, export metadata, data folder) | `engine/app_config.py` loads bundled `app.config.json` (copied into PyInstaller bundle) |
| Data folder (`%APPDATA%/<appId>`), projects folder | Derived at runtime from config |
| Export file metadata (PDF author/creator, notebook header) | Backend config |
| Docs (README, phases) | Rename script updates README title; phase docs say "app name from config" |

### `scripts/rename.mjs`
- `npm run rename "New Name" [--id com.new.app] [--short "New"]`
- Updates `app.config.json`, then patches: `package.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml`, `backend/pyproject.toml`, `README.md` title.
- Prints a diff summary; `--dry-run` supported; refuses if Git tree dirty unless `--force`.
- Warns that changing `appId` changes the data folder and keychain service name (offers migration note).

## Tasks
1. Clone + run candidate templates in scratch; check LICENCE files; record decision above.
2. Scaffold: Vite React-TS frontend, `src-tauri/` (Tauri 2), `backend/` (uv project, package `engine`).
3. Add `app.config.json`, `src/lib/appConfig.ts`, `backend/engine/app_config.py`, Rust `app_config.rs`.
4. Write `scripts/rename.mjs` + unit tests (Vitest) using a temp copy of the repo files.
5. Add brand assets + `npm run icons`.
6. Toolchains, pre-commit hooks (lint-staged / pre-commit), CI workflow (windows-latest).
7. `git init`, first commit `phase-01: foundation and app config`.

## Acceptance criteria & tests
- `npm run tauri dev` opens a window titled from config.
- `uv run pytest` and `npm test` pass; CI green.
- **Rename test:** `npm run rename "Test Name" --dry-run` lists all files; real run + rebuild shows "Test Name" in window title, `package.json`, `tauri.conf.json`, `pyproject.toml`; a test greps the repo for the old name outside allowed files (config, phases docs) and fails if found.
- No hard-coded "DataPilot" string in `src/`, `src-tauri/src/`, `backend/engine/` (lint rule / test).

## Dependencies
None.
