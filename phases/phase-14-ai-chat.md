# Phase 14 — AI Chat Core (Q&A with visible SQL)

**Ratings:** Complexity 4/5 · Risk **High** (answer reliability with small local models; executing model-written SQL safely) · Effort 3–4 days · Priority Must-have

## Goal
The right-hand AI chat panel answers questions about the data by generating SQL, running it read-only on DuckDB, and explaining results — always showing the SQL (viewable, editable, re-runnable). Includes suggested questions and per-project chat history.

## Scope
**In:** chat panel UI (threads, streaming, markdown, tables, inline charts from results), context builder (schema, types, dictionary, stats per privacy level), text-to-SQL agent loop (generate → validate → execute → repair on error, max 3 tries), read-only execution sandbox, result rendering, "Show SQL" + editor + re-run, suggested questions (from profile + template), chat history persisted per project, stop/regenerate/copy, model switcher in header.
**Out:** actions that change app/data (15); "Explain this" on charts (18).

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Agent orchestration | **PydanticAI** (MIT) · LangChain/LangGraph (MIT, heavy) · custom loop | **Custom small loop** on our gateway (≈200 lines): generate → validate → run → repair. Frameworks add weight and abstraction over a loop this simple; re-evaluate PydanticAI if tool flows grow ⏳ |
| SQL safety | **sqlglot** (MIT) parse + AST allow-list · DuckDB read-only connection | **Both**: parse must yield a single `SELECT`/`WITH`; deny-list functions (`read_csv`, `read_parquet`, `COPY`, `ATTACH`, `INSTALL`, `LOAD`, file/HTTP functions); execute on a **separate read-only DuckDB connection** with `enable_external_access=false`, statement timeout, `LIMIT` injection |
| Chat UI | **assistant-ui** (MIT) · Vercel AI SDK UI · custom shadcn | ⏳ evaluate **assistant-ui** (shadcn-styled, React primitives for threads/streaming) vs custom; pick for polish without lock-in |
| Markdown | **react-markdown** + remark-gfm (MIT) | Standard |
| Code editor (SQL) | **CodeMirror 6** (MIT) via `@uiw/react-codemirror` | Lighter than Monaco, SQL mode + schema autocomplete |

## Technical design
- `engine/ai/context.py` — builds compact schema prompt (table `current`, columns with semantic types, descriptions, sample values if allowed, key stats); token budget aware.
- `engine/ai/sql_agent.py` — prompt with few-shot examples tuned for small models; request structured JSON `{sql, explanation_plan}`; validate via sqlglot; execute; on error feed error back (≤ 3 retries); then stream a plain-language answer referencing the result (result rows sent to API models only if privacy ≥ `full`; otherwise only aggregate results ≤ N rows — configurable).
- Messages stored in `chat_threads`, `chat_messages(id, thread_id, role, content, sql, result_ref, model, provider, tokens, created_at)`; result tables cached in DuckDB `cache_chat_<id>` (bounded).
- Endpoints: `GET/POST /projects/{id}/chat/threads` · `GET /threads/{tid}/messages` · `POST /threads/{tid}/messages` (SSE stream of events: `thinking`, `sql`, `result`, `token`, `done`, `error`) · `POST /chat/sql/run` (user-edited SQL, same sandbox) · `GET /projects/{id}/chat/suggestions`.
- Frontend `features/chat/`: `ChatPanel`, `MessageList`, `SqlBlock` (collapsed by default, Edit → CodeMirror → Run), `ResultTable` (small TanStack table), `QuickChart` (auto Vega-Lite for 2-column results), `SuggestedQuestions`, `ThreadPicker`.

## Tasks
1. Read-only sandbox + sqlglot validator + **adversarial tests** (DROP, COPY, ATTACH, multi-statement, `read_csv('C:/…')`, very long queries).
2. Context builder honouring privacy levels (tests assert payload content).
3. SQL agent loop + evaluation set: 40 housing questions with expected answers; measure accuracy per model (qwen2.5:7b, llama3.2:3b, GPT, Claude, Gemini) → record in this file.
4. Chat UI with streaming, SQL block, results, quick charts, history, threads.
5. Suggested questions generator (rule-based from profile + template list; AI-refined if enabled).

## Acceptance criteria & tests
- "What affects price the most?" → reasonable answer with visible SQL (correlations / grouped averages).
- Editing SQL and re-running updates the result in place.
- No validator bypass in adversarial suite; queries time out at 10 s.
- History survives restart; switching models mid-thread works.
- Eval accuracy targets: API models ≥ 85%, qwen2.5:7b ≥ 65% (documented, informs UI hints like "For best results use an API model").

## Dependencies
Phases 10, 13.
