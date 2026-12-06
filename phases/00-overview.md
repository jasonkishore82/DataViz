# 00 — Project Overview

> Working name: **DataPilot** (placeholder — read from `app.config.json`, never hard-coded).
> Plan created 2026-12-06. Status of each phase lives in [`/progress.md`](../progress.md).

## 1. Product summary

A local-first, Tableau-like data analysis desktop app with a built-in AI assistant.
The user drops a CSV; the app reads every row, detects semantic column types, profiles the data,
helps clean it (reversibly), builds charts and dashboards, trains simple predictive models with a
what-if simulator, and exports reports. An AI chat panel (Ollama locally, or OpenAI / Anthropic /
Gemini via API) answers questions, shows the SQL/code behind every answer, and can act on the app
with preview + approval + undo. Single user, no server, no login; everything survives restarts.

## 2. Target environment (from Step 1 answers)

| Item | Answer | Planning consequence |
|---|---|---|
| OS | Windows 11 now; Mac/Linux later | Build/test on Windows only; keep code cross-platform (no Win-only APIs outside an adapter); Mac/Linux in Phase 29 |
| Hardware | 16 GB RAM, Intel i5-1335U, Intel Iris Xe (no NVIDIA) | Local LLMs run on CPU → default to small models (≈3–8B, Q4). Recommend `qwen2.5:7b`/`qwen3` class for tool use, `llama3.2:3b` for speed. API models are the "quality" path |
| Typical file size | ≤ ~50 MB (≈ ≤500k rows) | Whole dataset fits in DuckDB comfortably; profile full data (no sampling) under ~1M rows; perf target: 50 MB import < 5 s, grid scroll 60 fps |
| Distribution | Free / open source | All bundled deps must be OSI-licensed and redistributable; avoid AGPL in bundle; app licence chosen in Phase 01 (MIT or Apache-2.0 suggested); free OSS code-signing route investigated in Phase 27 |
| AI | OpenAI, Anthropic, Gemini keys; Ollama **not installed** | Onboarding must detect missing Ollama and guide install + model pull; API providers testable immediately |

## 3. Architecture

```mermaid
flowchart LR
  subgraph Desktop["Tauri 2 shell (Rust)"]
    W[WebView: React + TS + Vite<br/>shadcn/ui · Tailwind · TanStack · Graphic Walker]
    R[Rust core<br/>sidecar lifecycle · Job Object · token · updater · dialogs]
  end
  subgraph Sidecar["Python sidecar (PyInstaller) — 127.0.0.1:random port"]
    API[FastAPI /api/v1<br/>Bearer session token]
    SVC[Services<br/>import · types · profile · clean · viz · model · report · ai]
    LLM[LLM gateway<br/>any-llm-sdk]
    KC[keyring → Windows Credential Manager]
  end
  subgraph Disk["Local disk"]
    G[(global.sqlite<br/>recent projects · settings)]
    subgraph P["<Project>/"]
      O[original.csv — read-only]
      D[(data.duckdb — rows)]
      S[(project.sqlite — types · steps · charts · chat)]
    end
  end
  OL[Ollama :11434]
  CL[Cloud LLM APIs]

  W <-- "HTTP + SSE (token)" --> API
  R -- "spawn / kill tree / pass token via env" --> Sidecar
  W <-- "Tauri IPC" --> R
  API --> SVC --> D & S & O
  API --> G
  SVC --> LLM --> OL & CL
  LLM --> KC
```

**Key architectural rules**
1. **Original CSV is immutable.** `data.duckdb` holds `raw` (imported once) and `current` (raw + replayed cleaning steps). Steps are declarative JSON ops compiled to DuckDB SQL.
2. **Every mutation is an operation** (`op_log` table): cleaning steps, chart edits, AI actions → uniform undo/redo + activity history.
3. **Long tasks are jobs** (`/api/v1/jobs`, progress via SSE) — import, profile, train, export.
4. **Backend owns data and secrets**; frontend never touches files or keys directly (except Tauri file dialogs → path handed to backend).
5. **Name/branding from `app.config.json`** — runtime read by frontend (Vite import), backend (bundled JSON), Rust (build-time); `npm run rename` patches the files that cannot read it at runtime.
6. **Future-ready seams (not built):** repository layer behind interfaces; nullable `owner_id`/`workspace_id` columns; an `AuthProvider` + `Entitlements` interface with a local no-op implementation; storage paths via a `StorageLocator` → cloud sync, accounts, plans and teams can be added without rewrites (Phase 30).

## 4. Repository layout (target)

```
/app.config.json            name, shortName, tagline, appId, version, urls
/assets/brand/              logo.svg, icon.png (1024²) → generated icons
/package.json               frontend + scripts (dev, build, rename, test)
/src/                       React app (features/, components/, lib/, stores/)
/src-tauri/                 Rust shell, tauri.conf.json, capabilities
/backend/                   Python (uv) — package `engine/` (name-neutral)
/backend/tests/             pytest
/samples/housing.csv        sample dataset (+ templates/)
/scripts/                   rename.mjs, build-sidecar.ps1, gen-icons
/e2e/                       WebdriverIO + tauri-driver tests
/phases/  /progress.md      this plan
```

## 5. Phase list with ratings

Effort = focused build days (AI-assisted, incl. tests). Priority: **M** = Must-have, **S** = Should-have, **L** = Later.

| # | Phase | Cx | Risk (main risk) | Effort | Pri |
|---|---|---|---|---|---|
| 01 | [Foundation & app config](phase-01-foundation-config.md) | 2 | Low — template choice | 1–2 d | M |
| 02 | [Sidecar packaging spike](phase-02-sidecar-packaging.md) | 4 | **High** — PyInstaller + Tauri lifecycle / orphan processes / AV false positives | 3–4 d | M |
| 03 | [Storage core & projects API](phase-03-storage-core.md) | 3 | Medium — schema migrations, DuckDB file locking | 2–3 d | M |
| 04 | [UI shell & design system](phase-04-ui-shell.md) | 3 | Medium — visual quality bar | 3–4 d | M |
| 05 | [Start page & project management](phase-05-start-page.md) | 2 | Low — trash/restore edge cases | 2 d | M |
| 06 | [CSV import engine](phase-06-csv-import.md) | 3 | Medium — malformed / odd-encoding CSVs | 2–3 d | M |
| 07 | [Semantic type detection](phase-07-type-detection.md) | 3 | Medium — accuracy (IDs vs numbers, dates) | 2–3 d | M |
| 08 | [Data tab: grid & column inspector](phase-08-data-grid.md) | 3 | Medium — grid perf with server paging | 3 d | M |
| 09 | [Settings framework & keychain](phase-09-settings.md) | 2 | Low — keychain edge cases | 2 d | M |
| 10 | [Profile tab & health score](phase-10-profile.md) | 3 | Medium — speed vs depth, leakage heuristics | 3 d | M |
| 11 | [Clean engine: steps, undo/redo](phase-11-clean-engine.md) | 4 | **High** — correct step replay & undo semantics | 3–4 d | M |
| 12 | [Recipes & re-import replay](phase-12-recipes-reimport.md) | 3 | Medium — schema drift on new CSV | 2 d | S |
| 13 | [LLM gateway & Ollama onboarding](phase-13-llm-gateway.md) | 3 | Medium — provider differences, supply-chain hygiene | 2–3 d | M |
| 14 | [AI chat core (Q&A + SQL)](phase-14-ai-chat.md) | 4 | **High** — small-model reliability, safe SQL | 3–4 d | M |
| 15 | [AI actions with approval & undo](phase-15-ai-actions.md) | 4 | **High** — tool-calling reliability on local models | 3 d | M |
| 16 | [Calculated columns, groups, dictionary](phase-16-calc-columns.md) | 3 | Medium — safe formula evaluation | 2–3 d | S |
| 17 | [Visualize: drag-and-drop builder](phase-17-visualize-builder.md) | 3 | Medium — Graphic Walker ↔ DuckDB computation | 3 d | M |
| 18 | [Auto dashboard, compare, explain](phase-18-dashboard-explain.md) | 3 | Medium — chart-choice heuristics | 3 d | S |
| 19 | [Map view (offline)](phase-19-map-view.md) | 3 | Medium — offline basemap size | 2 d | S |
| 20 | [Model tab: one-click prediction](phase-20-model.md) | 3 | Medium — training time on CPU, leakage | 3 d | M |
| 21 | [What-if simulator](phase-21-what-if.md) | 2 | Low | 1–2 d | S |
| 22 | [Report export: PDF, slides, notebook](phase-22-report-export.md) | 3 | Medium — offline chart rendering | 3 d | S |
| 23 | [Productivity: palette, shortcuts, activity, session restore](phase-23-productivity.md) | 3 | Low | 2–3 d | M |
| 24 | [Resilience: autosave, crash recovery, backups](phase-24-resilience.md) | 3 | Medium — consistent backup of open DBs | 2–3 d | M |
| 25 | [Onboarding, help, what's new, feedback](phase-25-onboarding-help.md) | 2 | Low | 2 d | S |
| 26 | [Performance, accessibility & E2E QA](phase-26-qa-perf-a11y.md) | 3 | Medium — E2E tooling on Windows | 3 d | M |
| 27 | [Release: installer, signing, auto-update](phase-27-release.md) | 3 | Medium — code signing / SmartScreen | 2–3 d | M |
| 28 | [Import expansion: Excel, Parquet, joins, DBs](phase-28-import-expansion.md) | 3 | Medium — join UX | 3 d | L |
| 29 | [macOS & Linux builds](phase-29-cross-platform.md) | 3 | Medium — notarisation, needs a Mac | 2–3 d | L |
| 30 | [Future: accounts, cloud, billing (design only)](phase-30-future-cloud.md) | 5 | High — scope | design 1 d | L |

**Total Must + Should ≈ 70–85 build days.** Phases 01–11 deliver a usable offline analysis tool; 13–15 add AI; 17–22 add visual/model/report; 23–27 make it shippable.

### Milestones
- **M1 "Skeleton ships"** (01–05): installable app, projects persist, polished shell.
- **M2 "Data in"** (06–10): import, types, grid, settings, profile.
- **M3 "Clean & ask"** (11–16): reversible cleaning, AI chat with actions.
- **M4 "See & predict"** (17–22): charts, maps, models, reports.
- **M5 "Ship it"** (23–27): polish, resilience, QA, release.

## 6. Global conventions

- **Library-first:** each phase re-verifies its chosen libraries at phase start (versions, licence, maintenance) before coding — facts marked ✅ were verified on 2026-12-06; ⏳ means "verify at phase start".
- **Dependency hygiene:** lockfiles everywhere (`uv.lock`, `package-lock.json`/`pnpm-lock.yaml`, `Cargo.lock`); pinned versions with hashes for Python; `npm audit`/`pip-audit` in CI. (Motivated by the Oct-2026 LiteLLM PyPI compromise ✅.)
- **Testing:** pytest (backend), Vitest + Testing Library (frontend), `cargo test` (Rust), WebdriverIO + `tauri-driver` E2E (from Phase 26; smoke earlier).
- **Git:** one commit (or small series) per phase, message `phase-NN: <summary>`; tag milestones.
- **Done =** acceptance criteria pass + tests green + `progress.md` updated + demo instructions given.
