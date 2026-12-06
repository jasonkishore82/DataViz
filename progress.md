# Progress

> **Resume here.** Any new session: read this file, then `phases/00-overview.md`, then the file of the current phase.
> Rules: one phase at a time · library-first check before each feature · tests green before moving on · commit `phase-NN: …` · update this file · stop and get approval after each phase.

**App working name:** DataPilot (configured in `app.config.json`, from Phase 01)
**Current state:** 🟡 Planning finished, waiting for the user to approve the plan. No app code yet.
**Next action:** User reviews the phase list → on approval, start Phase 01.

## Decisions log
| Date | Decision |
|---|---|
| 2026-12-06 | Target: Windows 11 first (Mac/Linux later, Phase 29); 16 GB RAM, Intel Iris Xe → CPU-only local LLMs (≈3–8B); files ≤ ~50 MB; free/open-source distribution; user has OpenAI/Anthropic/Gemini keys, Ollama not installed |
| 2026-12-06 | Provisional library picks recorded in each phase file; notable changes from the brief: **any-llm-sdk instead of LiteLLM** (LiteLLM PyPI compromise Oct 2026 + heavy gateway); **fg-data-profiling** (renamed from ydata-profiling) only as an optional deep report, while the instant profile uses DuckDB; **PyInstaller onedir** instead of onefile; **Python `keyring`** for API keys |

## Phase status
Legend: ⬜ not started · 🟡 in progress · ✅ done · ⏸ deferred

| # | Phase | Pri | Status | Commit | Notes |
|---|---|---|---|---|---|
| 01 | Foundation & app config | M | ⬜ | | Pick the app licence (MIT/Apache-2.0) |
| 02 | Sidecar packaging spike | M | ⬜ | | High risk, proven early |
| 03 | Storage core & projects API | M | ⬜ | | |
| 04 | UI shell & design system | M | ⬜ | | |
| 05 | Start page & project management | M | ⬜ | | |
| 06 | CSV import engine | M | ⬜ | | |
| 07 | Semantic type detection | M | ⬜ | | |
| 08 | Data tab: grid & inspector | M | ⬜ | | |
| 09 | Settings framework & keychain | M | ⬜ | | |
| 10 | Profile tab & health score | M | ⬜ | | |
| 11 | Clean engine | M | ⬜ | | High risk |
| 12 | Recipes & re-import | S | ⬜ | | |
| 13 | LLM gateway & Ollama onboarding | M | ⬜ | | |
| 14 | AI chat core | M | ⬜ | | High risk |
| 15 | AI actions with approval | M | ⬜ | | High risk |
| 16 | Calculated columns, groups, dictionary | S | ⬜ | | |
| 17 | Visualize builder | M | ⬜ | | |
| 18 | Auto dashboard, compare, explain | S | ⬜ | | |
| 19 | Map view | S | ⬜ | | |
| 20 | Model tab | M | ⬜ | | |
| 21 | What-if simulator | S | ⬜ | | |
| 22 | Report export | S | ⬜ | | |
| 23 | Productivity features | M | ⬜ | | |
| 24 | Resilience & backups | M | ⬜ | | |
| 25 | Onboarding & help | S | ⬜ | | |
| 26 | QA, performance, accessibility | M | ⬜ | | |
| 27 | Release & updates | M | ⬜ | | |
| 28 | Import expansion | L | ⬜ | | |
| 29 | macOS & Linux | L | ⬜ | | |
| 30 | Future cloud (design only) | L | ⬜ | | |

## Future-ready seam checklist (see Phase 30)
- [ ] Repository interfaces (P03) · [ ] owner_id/workspace_id (P03) · [ ] UUID keys (P03) · [ ] op_log actor (P03/P11)
- [ ] StorageLocator (P03) · [ ] AuthProvider/Entitlements stubs (P03/P04) · [ ] Feature flags (P09)
- [ ] sqlglot SQL generation (P11/P16) · [ ] app.config.json everywhere (P01) · [ ] Opt-in telemetry pipe (P27)

## Session log
- 2026-12-06: Asked environment questions; researched libraries; wrote `phases/00-overview.md`, phase files 01–30 and this file. Waiting for approval.
