# Phase 04 — UI Shell & Design System

**Ratings:** Complexity 3/5 · Risk Medium (achieving a "commercial SaaS" visual bar; consistency across many screens) · Effort 3–4 days · Priority Must-have

## Goal
Build the VS Code-like workspace shell and design system every feature plugs into: theming (light/dark/system, accent, font size, density), layout regions, navigation tabs with badges, collapsible chat panel, status bar, standard empty/loading/error states, toasts and dialogs.

## Scope
**In:** design tokens, component library setup, app layout (left sidebar, top tabs, centre, right panel, status bar, gear), routing, state management, API client + query caching, toasts, error boundary, skeletons, empty-state component, theme toggle, notifications bell (UI only), help menu (stub).
**Out:** start-page content (05), actual tab features.

## Library research
| Area | Candidates | Decision & reason |
|---|---|---|
| Components | **shadcn/ui** (MIT, copy-in, Radix/Base UI primitives; supports Tailwind v4 + React 19 ✅) · Mantine (MIT) · Chakra | **shadcn/ui** — owned source = full design control, accessible primitives |
| Styling | **Tailwind CSS v4** (`@tailwindcss/vite`) | Pairs with shadcn; CSS variables for theming |
| Icons | **lucide-react** (ISC) | Default with shadcn, consistent stroke style |
| Layout panes | **react-resizable-panels** (MIT) · allotment | **react-resizable-panels** — used by shadcn "Resizable", persists sizes |
| Routing | **TanStack Router** (MIT, type-safe) · React Router 7 | **TanStack Router** — typed params/search, fits TanStack Query ⏳ verify |
| Server state | **TanStack Query** (MIT) | Caching, retries, invalidation |
| Client state | **Zustand** (MIT) · Jotai · Redux Toolkit | **Zustand** — tiny, simple, persist middleware |
| Toasts | **sonner** (MIT) | shadcn default |
| Theme | `next-themes`-style hook (custom ~30 lines) or **`@wrksz/themes`** ⏳ | Small custom `ThemeProvider` (class on `<html>`, `prefers-color-scheme` listener) — no Next.js dependency needed; justified as trivial |
| Fonts | **Inter / Geist** via `@fontsource` (OFL) | Bundled offline |
| i18n scaffold | **react-i18next** (MIT) | English only now; strings extracted from day one (Settings → Language later) |

## Technical design
```
src/
  app/            router.tsx, providers.tsx (Query, Theme, Tooltip, Toaster)
  layout/         AppShell.tsx, Sidebar.tsx, TopTabs.tsx, ChatPanel.tsx (shell), StatusBar.tsx, GearMenu.tsx
  components/ui/  shadcn components
  components/state/ EmptyState.tsx, LoadingState.tsx (skeletons), ErrorState.tsx, ErrorBoundary.tsx
  lib/            api/ (generated client + auth fetch), appConfig.ts, theme.ts, hotkeys.ts
  stores/         uiStore.ts (panel open/widths, active tab), projectStore.ts
  features/       data/ profile/ clean/ visualize/ model/ report/ (placeholders with EmptyState)
```
- Routes: `/` (start) · `/p/$projectId/$tab` where tab ∈ data|profile|clean|visualize|model|report.
- `TopTabs` takes badge counts from `GET /projects/{id}/badges` (stub returns zeros now).
- Status bar slots: rows × cols · save status (Saved ✓ / Saving… / Error) · active AI model + "Local"/"API" chip · backend health dot.
- Design tokens: CSS variables for `--background`, `--foreground`, `--primary` (accent from settings), radius, density scale (`compact|comfortable`), font scale.
- Visual direction: neutral greys, one accent, 8-px grid, subtle borders not heavy shadows, generous whitespace; dark mode tuned separately (not inverted). Use `frontend-design` skill guidance when building.

## Tasks
1. Install Tailwind v4 + shadcn (init, base components: button, input, dialog, dropdown, tabs, tooltip, badge, resizable, scroll-area, skeleton, sheet, command, sonner).
2. ThemeProvider (light/dark/system + accent + font size + density) persisted via settings API.
3. AppShell with resizable left/right panels, collapsible chat (Ctrl+Shift+A placeholder), status bar.
4. Router + placeholder tab pages using `EmptyState`.
5. API client wrapper (injects token, handles 401/backend-down → global banner + retry).
6. ErrorBoundary per region (a crash in a tab doesn't kill the shell).
7. Storybook? — **No** (cost); instead a hidden `/dev/ui` route showing all components in both themes for visual QA.
8. Vitest + Testing Library tests for theme switching, panel collapse persistence.

## Acceptance criteria & tests
- Theme toggle switches instantly; "system" follows OS change live; choice survives restart.
- Panel widths and chat collapsed state survive restart.
- Every placeholder tab shows a designed empty state; backend killed → friendly banner with retry, no white screen.
- Keyboard: tab navigation reachable; focus rings visible; axe check on `/dev/ui` has no serious violations.

## Dependencies
Phases 01–03.
