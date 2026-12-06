# Phase 29 — macOS & Linux Builds

**Ratings:** Complexity 3/5 · Risk Medium (macOS notarisation requires an Apple Developer account and a Mac; WebKitGTK rendering differences on Linux) · Effort 2–3 days · Priority Later

## Goal
Produce and test macOS (Apple Silicon + Intel or universal) and Linux (AppImage/.deb) builds from CI with the same features, updater and signing where possible.

## Scope
**In:** CI matrix (macos-latest, ubuntu-22.04+), PyInstaller builds per OS/arch (sidecar target-triple naming), macOS signing + notarisation (if account available), Linux packaging, platform adapters: process-tree cleanup (macOS/Linux: process group + `prctl(PR_SET_PDEATHSIG)` on Linux, kqueue/parent poll on macOS replacing Windows Job Object), keychain backends (macOS Keychain, Secret Service — `keyring` handles), file paths (`~/Library/Application Support/<appId>`, `~/.local/share/<appId>`), WebKit/WebKitGTK rendering QA (Graphic Walker, MapLibre WebGL).
**Out:** Mac App Store / Flatpak / Snap (later).

## Library research
All main components are already cross-platform (Tauri, PyInstaller, DuckDB, keyring, MapLibre). Platform specifics: Tauri's `tauri-action` supports multi-OS matrices ✅ (re-verify); `keyring` Linux needs Secret Service (gnome-keyring/KWallet) — fallback message if unavailable. No new libraries expected.

## Tasks
1. Abstract Windows-only code behind `platform/` adapters (should already be isolated since Phase 02).
2. CI matrix + artefacts; updater `latest.json` multi-platform.
3. QA pass on each OS (E2E suite from Phase 26 where tauri-driver supports it — note: tauri-driver lacks macOS WebDriver support ⏳ verify; manual checklist there).

## Acceptance criteria & tests
- Installers build in CI for all three OSes; app passes smoke checklist on each; sidecar never orphaned on each OS.

## Dependencies
Phases 26, 27.
