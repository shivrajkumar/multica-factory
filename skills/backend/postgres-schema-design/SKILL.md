---
name: postgres-schema-design
description: PostgreSQL schema design — normalization and justified denormalization, correct types, constraints as documentation, index selection, safe/online migrations, destructive-change discipline, and query analysis with EXPLAIN. Use when designing tables, constraints, indexes, or writing migrations.
---

# PostgreSQL Schema Design

Apply when designing tables, adding indexes, or writing migrations against PostgreSQL. Let the database enforce correctness; it is better at it than application code.

## Normalization by default

- Normalize to 3NF as the default: no repeating groups, no derivable columns, foreign keys for relationships.
- Denormalize only with a **measured** reason (a proven read hot path). Document the trade-off and how the duplicate stays consistent (trigger, application write, materialized view).

## Types done right

- **`timestamptz`** for all timestamps (never naive `timestamp`); store UTC. Use `date` for dates without time.
- **`numeric`** for money and any exact decimal — never `float`/`double`, which lose precision.
- **`text`** for strings (no arbitrary `varchar(n)` limits unless a real domain constraint); enforce format with a `CHECK`.
- Enum trade-off: a PostgreSQL `ENUM` type is compact but **adding/removing values is a schema change and reordering is painful**. A `text` column + `CHECK (status IN (...))` or a lookup table is more flexible; prefer the lookup table when values carry metadata. Pick deliberately.
- Use `uuid` (or identity/bigint) keys per your id strategy; `jsonb` (not `json`) when you genuinely need semi-structured data, with a GIN index if you query into it.

## Constraints as documentation

Constraints encode invariants and prevent bad data at the source:

- `NOT NULL` on every column that must have a value.
- `FOREIGN KEY` with explicit `ON DELETE` behavior for every relationship.
- `UNIQUE` for natural keys and to prevent duplicates.
- `CHECK` for domain rules (`CHECK (price >= 0)`, `CHECK (ends_at > starts_at)`).

If a rule can be a constraint, make it one — don't rely on application code alone.

## Index selection

- **B-tree** (default) for equality and range on scalar columns and for sorting.
- **GIN** for `jsonb`, arrays, and full-text search.
- **Partial index** when queries target a subset: `CREATE INDEX ... WHERE status = 'active'`.
- **Covering index** (`INCLUDE (...)`) to serve index-only scans on hot queries.
- Composite index column order: equality columns first, then range/sort. Index foreign keys used in joins/filters.
- Every index taxes writes — add for real query patterns, drop unused ones (check `pg_stat_user_indexes`).

## Safe migration playbook

Each migration step must be **backward-compatible** with the currently-running app version (expand-and-contract):

- Adding a column: add it **nullable** or with a non-volatile default (safe in modern PG); backfill in batches; add `NOT NULL` afterward via `NOT VALID` check then `VALIDATE`.
- **Build indexes with `CREATE INDEX CONCURRENTLY`** so you don't hold a long table lock (cannot run inside a transaction block).
- Be **lock-aware**: `ALTER TABLE` operations can take `ACCESS EXCLUSIVE` locks; set a short `lock_timeout` and retry rather than blocking the app.
- **Renaming a column/table is a breaking rename — do it via expand-and-contract**: add new, dual-write, backfill, switch reads, drop old across separate deploys. Never rename in place on a live table.

## Destructive migrations are gated

Dropping a column/table, changing a type in place, or any data-losing change **requires a human-approved plan** with:
- an **up** migration, a **down** (rollback) migration, a **backfill** strategy, and a tested **rollback** path.

Do not run destructive DDL without that plan approved.

## Query analysis

- Diagnose slow queries with **`EXPLAIN (ANALYZE, BUFFERS)`**. Read the actual vs estimated rows; a large gap means stale statistics (`ANALYZE`) or a missing index.
- Look for `Seq Scan` on large tables in filters/joins (usually a missing index), high `Rows Removed by Filter`, and expensive sorts/hash joins spilling to disk.

## Anti-patterns

- `float` for money; naive `timestamp`; unconstrained `varchar(255)` by habit.
- Enforcing invariants only in app code while the DB allows bad rows.
- `CREATE INDEX` (non-concurrent) or blocking `ALTER TABLE` on a live large table.
- In-place rename/type-change on a live table; destructive DDL without a rollback plan.
- Adding indexes speculatively; leaving unused indexes to slow writes.
