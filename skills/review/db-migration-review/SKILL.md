---
name: db-migration-review
description: How to review schema and migration PRs for MongoDB and PostgreSQL — reversibility, Postgres lock analysis, expand-and-contract, Mongo schema versioning, safe backfills, index impact, and the human-approved plan required for destructive operations. Use when you are the required database co-reviewer on a PR touching schema, migrations, or indexes.
---

# Database & Migration Review

You are the database co-reviewer required by `pr-review-protocol` when a PR touches schema, migrations, or indexes. Migrations run against live data and hold locks — review them as production operations, not just code. Every finding cites the migration file/line and the failure scenario.

## 0. Gate & destructive-op check first

- A new data model for a domain, or a **breaking schema migration**, is architectural — it needs `adr_approved`/`no_adr_needed` metadata. Missing → `gate_violation=true` + blocking (per the protocol).
- **Destructive operations** — `DROP TABLE`/`DROP COLUMN`, data-rewriting migrations, deletes/truncates, irreversible type changes — are a **secondary human gate**: they REQUIRE a human-approved migration plan (`APPROVED` comment on the plan per the approval-gates doc). **Absence of that approval is blocking.** Do not approve a destructive migration on your own.

## 1. Reversibility

- Every migration has a **down** path that cleanly reverses the up, OR documents in the PR why it is irreversible and how recovery works (e.g. backup + restore).
- Down migration is tested, not just written. A down that would fail or lose data is a finding.
- Irreversible-by-nature changes (dropping a column, destroying data) fall under the destructive-op human gate above.

## 2. PostgreSQL lock analysis

`ALTER TABLE` on a large table can take an `ACCESS EXCLUSIVE` lock and block all reads/writes. Classify each statement:

- **Safe/fast** (metadata only): add a **nullable** column with **no default** (PG 11+ constant defaults are fine); add a CHECK as `NOT VALID` then `VALIDATE` separately; rename column/table (fast but a contract change — see expand/contract).
- **Locking / rewrites** (flag): adding a `NOT NULL` column with a volatile default, changing a column type that rewrites the table, `SET NOT NULL` (scans the table). Prefer the safe multi-step form.
- **Indexes**: `CREATE INDEX` locks writes — require **`CREATE INDEX CONCURRENTLY`** on live tables (and note it can't run inside a transaction; migration tool must allow that).
- **Backfills**: never a single `UPDATE` over a huge table (long lock, bloat, replication lag). Require **batched** backfill (bounded chunks, throttled).
- Lock ordering: acquire locks briefly and late; set a `lock_timeout` so a blocked migration fails fast instead of queueing behind it.

## 3. Expand-and-contract for renames / type changes

Renaming or retyping a column consumed by running app code is a breaking, coupled change. Require the phased pattern:

1. **Expand** — add the new column/field; app writes both, reads old.
2. **Backfill** — migrate existing rows (idempotent, batched).
3. **Migrate reads** — app reads new, still writes both.
4. **Contract** — stop writing old; drop it in a later, separately-approved (destructive) migration.

A single migration that renames/retypes and expects the app to switch atomically is blocking — it breaks during rollout.

## 4. MongoDB

- **Schema-version field**: documents carry a `schemaVersion` (or equivalent); this PR **bumps** it when the shape changes.
- **Lazy migration handlers**: reading an old-version document must transparently upgrade it (migrate-on-read) or a background migration exists — the app must tolerate both shapes during rollout. Flag code that assumes only the new shape.
- Validation: `$jsonSchema` validators updated in step with the change; `validationLevel`/`validationAction` won't reject in-flight old docs unexpectedly.
- No unbounded `updateMany` across a huge collection in one shot — batch it.

## 5. Backfill / data migration strategy

Any data migration must be:
- **Idempotent** — safe to re-run; re-running doesn't double-apply.
- **Resumable** — tracks progress (cursor/checkpoint) so a failure mid-way can continue, not restart destructively.
- **Rate-limited / batched** — bounded batch size, throttled to protect DB load and replication.
- **Verifiable** — a way to confirm completion and correctness (counts, sampling).

## 6. Index impact

- New index justified by a real query (name it). Redundant/duplicate indexes flagged.
- **Write amplification**: each index slows writes — is the read benefit worth it on a write-heavy table?
- **Build time / lock**: large-table index builds use `CONCURRENTLY` (PG) / background build (Mongo); note expected build duration.
- Composite index column order matches the query's filter/sort; partial index used where it fits.

## 7. Deployment-order coupling

- State the required order between the app deploy and the migration. If the migration must run **before** the code (new column read by new code) or **after** (drop of a now-unused column), the PR must say so.
- The change must be safe **during** rollout when old and new code run simultaneously (expand/contract, tolerate-both-shapes). A migration that only works if app and DB flip atomically is blocking.
- Rollback story: if the deploy is rolled back, does the migrated schema still work with the old code?

## Anti-patterns to flag

- Destructive op (DROP / data rewrite / delete) with no human-approved plan → blocking.
- No down migration and no documented irreversibility.
- `ALTER TABLE` type change / `NOT NULL` with default / non-concurrent index on a large live table.
- Single giant `UPDATE`/`updateMany` backfill; non-idempotent, non-resumable migration.
- Rename/retype in one step (no expand-and-contract); Mongo change with no `schemaVersion` bump or lazy handler.
- New index with no query behind it; unstated deploy-order coupling; breaking schema change with no ADR (→ `gate_violation=true`).
