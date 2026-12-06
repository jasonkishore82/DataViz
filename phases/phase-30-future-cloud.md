# Phase 30 — Future: Accounts, Cloud Sync, Billing, Teams (Optional — Design Only)

**Ratings:** Complexity 5/5 · Risk High (scope explosion; turns a local app into a distributed system with security/compliance duties) · Effort design 1 day now; build est. 6–10 weeks later · Priority Later

## Goal
Not built now. Document how sign-up/login, profiles, plans & billing, licence keys, teams & roles, sharing, cloud sync (PostgreSQL), admin panel and usage analytics can be added **without a rewrite**, and verify that earlier phases kept the required seams.

## Seams kept in earlier phases (checklist to verify during each phase)
| Seam | Where | Purpose |
|---|---|---|
| Repository interfaces (Protocols) over SQLAlchemy | Phase 03 | Swap/add PostgreSQL-backed repos |
| Nullable `owner_id`, `workspace_id` on projects & shared entities | Phase 03 | Multi-user ownership |
| UUID primary keys + `created_at/updated_at` everywhere | Phase 03 | Sync/merge-friendly |
| `op_log` with actor field | Phases 03, 11 | Sync via operation replay; audit for teams |
| `StorageLocator` | Phase 03 | Project files in cloud object storage |
| `AuthProvider` (local no-op) + `Entitlements` (all features enabled) interfaces | Phase 03/04 | Plug real auth and plan checks in one place |
| Feature flags in settings schema | Phase 09 | Gate paid features |
| sqlglot-generated SQL | Phases 11, 16 | Transpile DuckDB SQL → PostgreSQL for server execution |
| All config/name in `app.config.json` | Phase 01 | White-label / product rename |
| Opt-in telemetry pipe (Sentry protocol) | Phase 27 | Extend to opt-in usage analytics |

## Future architecture sketch
```mermaid
flowchart LR
  Desktop[Desktop app] -- "sync ops + files (opt-in)" --> API[Cloud API (FastAPI)]
  API --> PG[(PostgreSQL)]
  API --> S3[(Object storage)]
  API --> Auth[Auth provider<br/>e.g. OIDC]
  API --> Billing[Billing provider]
  Admin[Admin panel] --> API
```

## Library research (to redo at build time)
Candidates to evaluate then: auth — Supabase Auth / Clerk / Auth.js / Keycloak (self-host); billing — Stripe / Paddle / Lemon Squeezy (merchant-of-record suits solo devs); licence keys — Keygen (has OSS self-host); sync — ElectricSQL / PowerSync / custom op-log sync; analytics — PostHog (self-hostable, opt-in). No decisions now.

## Tasks (now)
1. During Phases 03–27, tick the seam checklist above in `progress.md`.
2. At this phase: write a full design doc and threat model before any build.

## Acceptance criteria
- Seam checklist fully ticked by end of Phase 27.

## Dependencies
All prior Must-have phases.
