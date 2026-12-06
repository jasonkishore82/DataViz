# Phase 27 — Release: Installer, Signing, Auto-Update, Opt-in Error Reports

**Ratings:** Complexity 3/5 · Risk Medium (Windows SmartScreen without a trusted certificate; updater key management) · Effort 2–3 days · Priority Must-have

## Goal
Ship a trustworthy Windows installer from CI, with in-app update checks and installs, release notes, and opt-in crash/error reporting — suitable for free open-source distribution.

## Scope
**In:** NSIS installer polish (name/icon from config, per-user install, start-menu shortcut, uninstall keeps or removes data — user choice), release workflow (GitHub Actions + `tauri-action`, artefacts + `latest.json`), updater (check on startup per setting, "Update available" notification, install & restart, What's New after), updater signing key management, Windows code signing (investigate free OSS options), opt-in error reporting (off by default), Settings → Updates (version, check now, channel stable/beta).
**Out:** Mac/Linux artefacts (29), store distribution.

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Updater | **tauri-plugin-updater** (official) with GitHub Releases `latest.json` ✅; `tauri-action` emits `latest.json` automatically ✅; prefer NSIS for updates (`updaterJsonPreferNsis`) ✅ | Official plugin + tauri-action. Note: updater signature ≠ OS code signing ✅; **losing/rotating the updater key strands users** ✅ → key stored in GitHub secrets + offline backup |
| Code signing | Azure Trusted Signing (paid, cheap) · OV/EV certificate (paid) · **SignPath Foundation free OSS signing** ⏳ verify eligibility · unsigned (SmartScreen warning) | ⏳ Apply to SignPath OSS program; fallback: Azure Trusted Signing; document SmartScreen behaviour for unsigned builds in README |
| Error reporting | **Sentry** SDKs (MIT client; SaaS free tier or self-host) · GlitchTip (MIT, Sentry-compatible, self-hostable) · local-only crash files | **Opt-in, Sentry-protocol client** (`sentry-sdk` Python, `@sentry/react`, `tauri-plugin-sentry` ⏳) pointed at a DSN configured in `app.config.json` (empty = disabled); scrub PII + data values |

## Technical design
- `.github/workflows/release.yml` on tag `v*`: build sidecar (PyInstaller) → `tauri build` → sign (if secrets present) → upload release + `latest.json`.
- `app.config.json.urls.updates` → updater endpoint (rename script patches `tauri.conf.json` plugin config).
- NSIS hooks: kill running sidecar before file copy (known issue ✅); optional "remove my data" checkbox on uninstall.
- Error reporting toggle in Settings → Advanced/Privacy, with "What is sent" preview.

## Tasks
1. Installer config + hooks; test install/upgrade/uninstall on clean VM/Sandbox.
2. Release workflow + updater key generation + docs (`docs/RELEASING.md`).
3. Updater UI (Settings → Updates, notification, restart prompt).
4. Code signing route decision and setup.
5. Opt-in error reporting with scrubbing tests.

## Acceptance criteria & tests
- Tag `v0.1.0` → CI publishes installer; installing v0.1.0 then publishing v0.1.1 → app offers and applies update, shows What's New.
- Uninstall offers to keep data; reinstall picks it up.
- Error reporting sends nothing unless enabled (network test).

## Dependencies
Phases 02, 24, 25, 26.
