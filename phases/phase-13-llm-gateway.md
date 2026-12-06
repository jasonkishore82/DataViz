# Phase 13 — LLM Gateway, Privacy Controls & Ollama Onboarding

**Ratings:** Complexity 3/5 · Risk Medium (provider API differences, streaming/tool-call quirks, dependency supply-chain risk) · Effort 2–3 days · Priority Must-have

## Goal
One backend gateway to talk to Ollama, OpenAI, Anthropic and Gemini (streaming, tool calls, structured output), with model picker, test connection, privacy levels that control what data may leave the machine, and Ollama detection + guided setup for this machine (16 GB RAM, CPU-only).

## Scope
**In:** provider abstraction, model listing, streaming chat, tool/function calling, JSON-mode/structured output, token & cost estimate display (API), timeouts/retries/cancel, Settings → AI Models (provider, model, API keys, Test connection), Settings → Privacy (levels + local-only switch), Ollama detection (`http://127.0.0.1:11434/api/tags`), install guidance, model recommendations with RAM fit, one-click `ollama pull` with progress, "data stays local" indicator.
**Out:** chat UI (14), actions (15).

## Library research
| Candidate | Licence | Status | Assessment |
|---|---|---|---|
| **LiteLLM** | MIT (+ enterprise dir) ✅ | Very active (v1.112 stable ✅) | Broadest provider coverage, but large proxy/gateway codebase, frequent CVEs in proxy, and a **compromised PyPI release (v1.107.0, Oct 21 2026)** ✅ — heavy surface for a desktop app |
| **any-llm-sdk** (Mozilla.ai) | Apache-2.0 ⏳ verify | v1.15.0, May 2026 ✅; v1 "stable for production" ✅ | Thin unified `completion()` over **official provider SDKs**; extras per provider (`[openai,anthropic,gemini,ollama]`); unified exceptions ✅ |
| Official SDKs directly (`openai`, `anthropic`, `google-genai`, `ollama`) | MIT/Apache | Active | Max control; we'd write ~4 adapters for streaming + tool calls |

**Decision:** **any-llm-sdk** behind our own `LLMProvider` interface, pinned with hashes. Reason: smaller footprint than LiteLLM, uses official SDKs, still one API. Our interface lets us drop to direct SDK adapters per provider if any-llm lags a feature (e.g. Gemini tool-call streaming) — verify Gemini + Ollama tool calling support at phase start.

**Local model recommendations (CPU-only, 16 GB):** `qwen2.5:7b` / `qwen3` (~8B, Q4, ≈5 GB RAM) for tool calling — Qwen family most reliable at tool calls via Ollama ✅; `llama3.2:3b` / `qwen3:4b` for fast chat; avoid >14B. 3B models often pick the right tool but mis-format arguments ✅ → use structured-output retries (Phase 14). Re-check current Ollama library at phase start.

## Technical design
- `engine/ai/providers/base.py` — `LLMProvider.stream(messages, tools?, response_schema?) -> AsyncIterator[Event]`, `list_models()`, `test()`.
- `engine/ai/gateway.py` — resolves active provider/model from settings (+ per-project override), reads key via `secrets.py`, applies **privacy filter** before sending.
- **Privacy levels** (per provider type; local Ollama always allowed full access):
  1. `local_only` — API providers disabled entirely
  2. `schema` — column names + types only
  3. `schema_stats` — + aggregate stats (default for API)
  4. `sample` — + N sample rows (N configurable, default 20)
  5. `full` — query results may be sent (still never raw file upload)
  The context builder (Phase 14) asks the gateway what it may include; every outbound payload is logged (redacted) in an "AI data log" viewer.
- Endpoints: `GET /ai/providers` · `GET /ai/models?provider=` · `POST /ai/test` · `GET /ai/ollama/status` · `POST /ai/ollama/pull` (job, streams progress from Ollama `/api/pull`) · `GET /ai/recommendations` (uses `psutil.virtual_memory()`, CPU/GPU info).
- Frontend: `features/settings/ai/*`, `ModelSwitcher` (status bar + chat header), `PrivacyIndicator` (🔒 "Data stays local" green / "Sending schema+stats to Anthropic" amber).

## Tasks
1. Provider interface + any-llm adapter; contract tests with recorded fixtures (no live calls in CI) + optional live smoke tests with your keys (`-m live`).
2. Ollama detection, recommendations, pull with progress, install link (opens browser to ollama.com download).
3. Privacy filter + outbound payload log.
4. Settings UI + model switcher + indicator.
5. Cancellation (abort stream) and timeouts; friendly errors (invalid key, quota, model not found, Ollama not running).

## Acceptance criteria & tests
- With your OpenAI/Anthropic/Gemini keys: Test connection succeeds for each; invalid key shows clear message.
- Without Ollama: settings show "Ollama not detected" + install guide; after install, detection works and pulling `qwen2.5:7b` shows progress.
- Privacy `schema` level: outbound payload test asserts no data values are present.
- Local-only switch blocks all API calls (test).

## Dependencies
Phase 09.
