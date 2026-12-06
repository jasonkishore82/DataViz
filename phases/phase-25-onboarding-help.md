# Phase 25 — Onboarding Tour, Help Centre, What's New, Feedback

**Ratings:** Complexity 2/5 · Risk Low (tour breaking when layout changes) · Effort 2 days · Priority Should-have

## Goal
New users succeed in their first five minutes: a first-run tour, AI setup wizard (detect Ollama, choose model or API key), contextual help, an offline help centre, "What's new" after updates, and a feedback form.

## Scope
**In:** first-run wizard (welcome → theme → AI setup [Ollama detection + recommended model for 16 GB CPU / or API key] → privacy choice → open sample project), guided tour of workspace regions (skippable, replayable from Help), contextual "?" hints on complex panels, help centre (searchable Markdown articles bundled offline), keyboard cheat-sheet (from 23), What's New dialog driven by bundled changelog (shown once per version), feedback form (category, message, optional diagnostics bundle, saved locally + "open email/issue" link — no hidden network calls), Settings → About (version, licences list, links).
**Out:** in-app chat support, analytics.

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Product tour | **driver.js** (MIT, framework-agnostic, lightweight, no deps ✅) · react-joyride (MIT, React-native, ~26 KB, heavier ✅) · onborda (Next.js-oriented ✅) · Reactour (MIT) | **driver.js** — light, stable, styles easily to match shadcn; thin React hook wrapper ⏳ re-check react-joyride's React 19 support as alternative |
| Help content | Bundled Markdown + **react-markdown** (already used) + Fuse.js search | No CMS needed offline |
| Licences list | **license-checker-rseidelsohn** (npm, BSD) + **pip-licenses** (MIT) + `cargo-about` (MIT/Apache) | Generate `third-party-licenses.json` at build time → About screen |
| Changelog | **changesets** (MIT) ⏳ or conventional commits + git-cliff (MIT/Apache) | **git-cliff** generating `CHANGELOG.md` → bundled JSON for What's New |

## Technical design
- `features/onboarding/`: `FirstRunWizard`, `useTour(tourId)` (driver.js), tours defined as data keyed to `data-tour="..."` attributes (stable selectors, survive refactors).
- `content/help/*.md` with frontmatter (title, keywords, related) → `features/help/HelpCentre`.
- Feedback stored in global SQLite `feedback`; "Copy diagnostics" builds zip (logs redacted, versions, settings minus secrets).
- About: name/version/tagline/links from `app.config.json`; licences from generated JSON.

## Tasks
1. First-run wizard with AI setup reusing Phase 13 endpoints.
2. Tours + "?" hints.
3. Help centre with 10–15 core articles (import, types, cleaning, charts, AI privacy, models, backups, shortcuts).
4. What's New + changelog pipeline; feedback form; licence generation; About screen.

## Acceptance criteria & tests
- Fresh profile → wizard → sample project opened with tour in < 2 minutes.
- Without Ollama the wizard explains installation and offers API setup instead; with an API key it tests the connection.
- What's New appears once after version bump.
- About lists all bundled third-party licences.

## Dependencies
Phases 05, 13, 23.
