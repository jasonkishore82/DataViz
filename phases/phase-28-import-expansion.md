# Phase 28 — Import Expansion: Excel, Parquet, Joins, Database Connections

**Ratings:** Complexity 3/5 · Risk Medium (join UX for non-technical users; DB driver packaging) · Effort 3 days · Priority Later

## Goal
Extend import beyond CSV: Excel (multi-sheet), Parquet/JSON, combine multiple files (append/union and joins with key suggestions), and read-only database connections (PostgreSQL, MySQL, SQLite) importing a table or query snapshot.

## Scope
**In:** file type detection, Excel sheet picker + header row detection, Parquet direct load, multiple sources per project (`sources` table; each with its own `original.*`), union with column alignment, join wizard (key suggestions by name/type/overlap %, join-type explanation with Venn preview, row-count impact), DB connection manager (credentials in keychain), snapshot import + refresh replaying steps (Phase 12).
**Out:** live query federation, write-back to DBs.

## Library research
| Need | Candidates | Decision (provisional) |
|---|---|---|
| Excel | **python-calamine** (MIT, Rust, fast) · openpyxl (MIT, slow) · DuckDB `excel` extension ⏳ | **python-calamine** for reading; openpyxl only if formatting needed |
| Parquet/JSON | **DuckDB native readers** | Built-in |
| DB connections | **DuckDB `postgres`/`mysql`/`sqlite` scanner extensions** (MIT; must be bundled offline ⏳) · SQLAlchemy + drivers (psycopg MIT/LGPL ⏳, PyMySQL MIT) · ConnectorX (MIT) | ⏳ Prefer DuckDB scanners (one engine, fast); verify offline extension bundling in PyInstaller, else SQLAlchemy + psycopg/PyMySQL |
| Key suggestions | Custom (overlap via DuckDB `COUNT(DISTINCT)` joins) + RapidFuzz names | Custom, small |

## Technical design
- Project model change: `sources(id, name, kind, path_or_conn_ref, original_path, imported_at)`; `raw_<source>` tables; `current` built from a **source graph** (union/join nodes) + steps. Phase 03 schema already reserves `sources` (single row for CSV).
- Join wizard → a `join` node, previewed like steps.

## Tasks
1. Excel + Parquet import paths through existing import job.
2. Multi-source model + union + join wizard.
3. DB connections + keychain credentials + snapshot/refresh.

## Acceptance criteria & tests
- Excel workbook with 3 sheets → pick sheet → imported; Parquet imports instantly.
- Joining housing with a city-demographics CSV suggests `city` as key, shows match rate, produces expected row count.
- Postgres table snapshot imports; refresh replays steps.

## Dependencies
Phases 06, 11, 12.
