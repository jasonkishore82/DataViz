# Phase 26 — Performance, Accessibility & End-to-End QA

**Ratings:** Complexity 3/5 · Risk Medium (E2E tooling for Tauri on Windows is less mature than web tooling) · Effort 3 days · Priority Must-have

## Goal
Lock in quality before release: automated end-to-end tests of the real packaged app, performance budgets enforced in CI, an accessibility audit and fixes, and a visual consistency pass across light/dark.

## Scope
**In:** E2E suite (create project → import → profile → clean → chart → model → report → restart → state restored), perf benchmarks (import, grid scroll, profile, train, startup) with budgets, memory profiling with the 50 MB file, a11y audit (keyboard-only walkthrough, screen reader labels, contrast in both themes, reduced-motion), visual regression snapshots of key screens, UI copy review, error-state review.
**Out:** formal security pen-test (lightweight checklist only).

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Desktop E2E | **WebdriverIO + `tauri-driver`** (official Tauri WebDriver approach; Windows via msedgedriver) · Playwright against Vite dev server (not the real app) | **WebdriverIO + tauri-driver** for packaged-app flows ⏳ verify Tauri 2 docs; **Playwright** for fast component-level/browser flows against the dev frontend with a real backend |
| A11y | **axe-core** (MPL-2.0, test-only, not bundled) via `@axe-core/playwright` / `vitest-axe` | Industry standard |
| Perf | **pytest-benchmark** (BSD) backend; WebView perf via Playwright tracing + React Profiler | Budgets stored in `perf-budgets.json`, CI fails on > 20% regression |
| Visual regression | Playwright `toHaveScreenshot` | Built-in |

## Technical design
- `e2e/` (WebdriverIO specs) + `tests-web/` (Playwright); fixtures generate 50 MB CSV on the fly.
- CI: windows-latest job builds app, runs E2E headful via virtual display (Windows runners have a desktop session).
- Security checklist: token auth everywhere, CSP in `tauri.conf.json`, capabilities least-privilege, no `shell:allow-execute` beyond sidecar, SQL sandbox tests, dependency audit (`pip-audit`, `npm audit`, `cargo audit`).

## Tasks
1. E2E happy path + 5 error paths (bad CSV, backend crash, no AI configured, invalid key, disk full simulation).
2. Perf budgets + benchmarks; fix regressions.
3. A11y audit + fixes; keyboard-only run-through documented.
4. Visual snapshots both themes; copy and empty/error state review.
5. Security checklist sign-off.

## Acceptance criteria & tests
- E2E suite green in CI on packaged build.
- Budgets met: cold start < 3 s, 50 MB import < 5 s, profile < 10 s, grid 60 fps, training < 60 s, idle RAM < 600 MB (record actuals).
- No serious/critical axe violations; full workflow possible keyboard-only.

## Dependencies
Phases 01–25 (all Must-haves).
