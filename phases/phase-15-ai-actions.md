# Phase 15 — AI Actions with Preview, Approval & Undo

**Ratings:** Complexity 4/5 · Risk **High** (tool-calling reliability, especially local CPU models; ensuring nothing changes without approval) · Effort 3 days · Priority Must-have

## Goal
Let the AI act on the app — filter the grid, create a chart, add a calculated column, propose cleaning steps, switch tabs — through typed tools. Any change to data is shown as a preview and requires explicit approval; every applied action is undoable.

## Scope
**In:** tool registry (typed schemas), action cards in chat (Preview · Apply · Edit · Dismiss), UI-only actions (navigate, filter grid, highlight column) applied immediately but undoable; data-changing actions (clean steps, calculated columns) require approval; chart creation saved as draft; undo from chat card and global Ctrl+Z; audit in activity log.
**Out:** multi-step autonomous agents; actions on files outside the project.

## Library research
- Tool calling via the gateway (Phase 13; any-llm unified tool-call format). Schemas generated from **Pydantic** models (`model_json_schema()`), the same models used by the REST API → one source of truth.
- Fallback for models without native tool calling: **JSON structured output** prompt + Pydantic validation + retry (custom, small). Options checked: `instructor` (MIT, ⏳ verify) offers validated structured output across providers — adopt if it plays well with any-llm; else custom retry loop.
- Frontend action bus: **custom** typed event bus (Zustand store) — trivial, no library needed.

## Technical design
- Tools (v1): `navigate(tab)`, `set_grid_filters(filters[])`, `sort_grid(...)`, `select_column(name)`, `propose_clean_steps(steps[])`, `add_calculated_column(name, expression|description)`, `create_chart(spec)`, `run_query(sql)` (read-only, from Phase 14), `set_column_type(name, type)`, `explain(target)`.
- Each tool definition: `{name, schema, risk: ui|data, executor, inverse}`. `data` tools return a **proposal** `{id, kind, preview}` — preview uses Phase 11 `/steps/preview` (row counts + before/after sample).
- `POST /projects/{id}/proposals/{pid}/apply` · `/reject` · `/edit`; applying creates steps with `source: ai` and records `op_log` entry referencing chat message.
- Frontend: `ActionCard` (diff preview, buttons, "Applied ✓ · Undo"), `actionBus` executes UI tools, global undo stack merges UI + data ops (op_log driven).
- Safety: server re-validates every proposal; AI can never call apply itself; rate-limit consecutive tool calls (max 5 per turn).

## Tasks
1. Tool registry + schemas + executors; proposals store + endpoints.
2. Structured-output fallback + retries; eval: 25 action prompts per model, record success rates here.
3. ActionCard UI + undo integration.
4. Tests: proposal never mutates data before apply (hash check); undo restores state; malformed tool args rejected gracefully.

## Acceptance criteria & tests
- "Show only houses in Pune under 50 lakh" → grid filters applied with Undo.
- "Remove duplicate rows" → preview shows N rows affected → Apply → step added (source AI) → Undo removes it.
- "Add price per square foot" → calculated column proposal with formula shown → Apply → column appears.
- Reject leaves data unchanged; all actions appear in activity history.

## Dependencies
Phases 11, 14 (calculated columns finished in 16 — tool wired then; charts tool wired in 17).
