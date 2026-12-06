# Phase 23 — Productivity: Command Palette, Shortcuts, Notifications, Activity, Session Restore

**Ratings:** Complexity 3/5 · Risk Low (shortcut conflicts with WebView/OS) · Effort 2–3 days · Priority Must-have

## Goal
Make the app feel fast and professional: Ctrl+K command palette for every action, customisable keyboard shortcuts, a notifications centre, an activity history, single-instance behaviour, and reopening exactly where the user left off (project, tab, scroll, chat thread, panel sizes).

## Scope
**In:** command registry (all actions register title, icon, shortcut, handler, context), cmdk palette (actions, projects, columns, charts, settings search), shortcut manager + Settings → Shortcuts editor with conflict detection, notifications centre (job completions, errors, updates) using `notifications` table, activity history view (from `op_log`, filterable, with undo where possible), session restore (`app_state` + per-project `ui_state`), single-instance (second launch focuses existing window / opens dropped file).
**Out:** global OS-level hotkeys.

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Command palette | **cmdk** (MIT, shadcn `Command`) · kbar (MIT) | **cmdk** — already in shadcn, accessible |
| Shortcuts | **react-hotkeys-hook** (MIT) · tinykeys (MIT, tiny) · hotkeys-js | **tinykeys** under our registry (we need a central registry for customisation + display anyway) ⏳ compare at start |
| Single instance | **tauri-plugin-single-instance** (official) | Official plugin |
| Window state | **tauri-plugin-window-state** (official) | Restores size/position/maximised |
| Native notifications (when app in background) | **tauri-plugin-notification** (official) | For long jobs finishing while minimised |

## Technical design
- `src/lib/commands/registry.ts` — `registerCommand({id, title, group, icon, keys, when, run})`; palette and menus render from it; AI tools (Phase 15) can reuse command ids.
- Shortcut overrides stored in settings `shortcuts.overrides`.
- Activity: `GET /projects/{id}/activity?kind=&actor=` from `op_log`; entries link to target (step, chart, chat message).
- Session restore: on every navigation/scroll (debounced) save `ui_state`; on launch read `app_state.lastProjectId` (Settings → General → Startup: "Reopen last project" | "Show start page").

## Tasks
1. Command registry + palette with sections and recent commands.
2. Shortcut manager + editor + conflict detection + cheat-sheet dialog (`?`).
3. Notifications centre (bell) + native notifications for background jobs.
4. Activity view.
5. Session restore + window state + single instance.

## Acceptance criteria & tests
- Ctrl+K → type "dupl" → "Remove duplicate rows" runs.
- Rebinding a shortcut persists and shows everywhere it's displayed.
- Close app on Clean tab with chat thread X open → relaunch → same project/tab/thread/scroll.
- Launching app twice focuses the first window.

## Dependencies
Phases 04, 11, 14.
