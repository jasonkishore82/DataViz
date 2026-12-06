# Phase 09 — Settings Framework & Keychain

**Ratings:** Complexity 2/5 · Risk Low (keychain access edge cases, settings schema evolution) · Effort 2 days · Priority Must-have

## Goal
A searchable Settings screen (gear ⚙️ bottom-left) driven by a typed settings schema, with per-project settings and secure API-key storage in Windows Credential Manager.

## Scope
**In:** settings registry (schema with key, type, default, section, label, description, keywords), searchable UI with sections — General, Appearance, AI Models, Privacy, Data, Shortcuts, Backup, Updates, Advanced, About; per-project settings dialog; keychain service; settings change events. Sections whose features arrive later show their controls disabled with "coming in a later update" or are hidden behind feature flags.
**Out:** feature logic behind settings (AI test connection in 13, backup in 24, updates in 27, shortcuts editor in 23).

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Keychain | **Python `keyring`** (MIT, mature, Windows Credential Manager/macOS Keychain/Secret Service) · `tauri-plugin-keyring-store` (pre-1.0, v0.1.5 ✅) · `tauri-plugin-configurate` (pre-release ✅) | **Python `keyring`** — the backend makes LLM calls, so keys never need to cross into the WebView; mature and cross-platform. PyInstaller needs its Windows backend hidden import ⏳ |
| Settings schema/validation | **Pydantic v2** (backend) + **zod** (frontend, MIT) | Pydantic is the source of truth; JSON Schema exported → frontend renders forms generically |
| Forms | **react-hook-form** (MIT) + zod resolver | Standard with shadcn Form |
| Settings search | **Fuse.js** (already used) | Fuzzy over label/description/keywords |

## Technical design
- `engine/settings/schema.py` — `AppSettings` Pydantic model grouped by section; each field has `json_schema_extra={section, keywords, restartRequired}`.
- `GET /settings/schema` (JSON Schema) · `GET /settings` · `PATCH /settings` (validated; emits `settings.changed` on an SSE event stream `/events`).
- `GET/PATCH /projects/{id}/settings` — name, default AI model, privacy override, number/date format override.
- `engine/secrets.py` — `set_api_key(provider, key)`, `has_api_key`, `delete_api_key`; service name = `<appId>`; **keys are write-only from the UI** (UI shows "•••• set", never reads it back).
- Frontend `features/settings/`: `SettingsPage.tsx` (left nav + search + content), `SettingField.tsx` (renders by schema type), `ApiKeyField.tsx`.

## Tasks
1. Settings schema + endpoints + migration of defaults.
2. Keychain service + tests (use `keyring` in-memory backend in tests).
3. Generic settings UI with search highlighting and deep links (`/settings#ai.provider`).
4. Appearance settings wired to ThemeProvider (from Phase 04).
5. About section reads name/version/licences placeholder from config.

## Acceptance criteria & tests
- Searching "dark" jumps to Appearance → Theme; "key" finds API keys.
- API key saved → visible in Windows Credential Manager under the app id; not present in any SQLite/log file (test greps DB + logs).
- Invalid values rejected with inline message; settings persist across restart.
- Per-project setting overrides global where applicable.

## Dependencies
Phases 03, 04.
