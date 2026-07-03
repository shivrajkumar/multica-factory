---
name: data-pipeline-design
description: Principles for reliable data pipelines — idempotency, incremental extraction, backfills, ELT layering, data-quality checks, orchestration, source-specific extraction (Mongo/Postgres/Shopify/webhooks), warehouse modeling, and privacy. Use when designing, building, or reviewing ingestion/ETL/ELT jobs or warehouse models.
---

# Data Pipeline Design

Apply when designing, building, or reviewing any data pipeline (ingestion, transformation, warehouse modeling). The goal is correctness under retries and change: a pipeline that is fast but silently wrong is a liability.

## Idempotency

- Every run must be **safe to re-run** with the same inputs and produce the same result — no duplicates, no double-counting.
- Use natural or surrogate **dedupe keys** and load with upsert/merge (`MERGE`, `INSERT … ON CONFLICT`) or partition-overwrite, not blind append.
- Make side effects idempotent too (don't send an email twice on retry). Design for at-least-once delivery; achieve effectively-once with keys.

## Incremental extraction

- Extract incrementally using a **watermark** — a cursor on `updated_at`/`_id`/LSN/sequence — persisted per source, advanced only after a successful load.
- Handle **late-arriving data**: re-scan a lookback window (e.g. last N hours/days) rather than trusting a strict `> watermark`, because source clocks and out-of-order writes miss rows. Reconcile with dedupe keys.
- Prefer source change signals (updated timestamps, change streams, CDC) over full scans. Reserve full refresh for small dimension tables.

## Backfills as first-class

- Design every pipeline to be backfillable from day one — the same transform code must run for historical ranges.
- Backfills are **bounded, resumable, and rate-limited**: chunk by time/id range, checkpoint progress so a failure resumes rather than restarts, and throttle to protect sources.
- **Never hammer production DBs** — run backfills against a **read replica** / exported snapshot. A destructive or large backfill against prod is a human-approved migration plan (see `docs/02-approval-gates.md`).

## ELT layering

- Layer explicitly: **raw** (immutable landing, exact source copy incl. ingested-at) → **staging** (typed, cleaned, deduped, renamed) → **marts** (business-facing, modeled facts/dimensions).
- Raw is append-only and never edited — it's the replay source. All corrections happen downstream so you can rebuild.
- Do transformations in **SQL** in the warehouse where possible (versioned, testable, e.g. dbt); reserve code (Python) for extraction and things SQL can't express.
- Keep transforms deterministic and rebuildable from raw.

## Data-quality checks as code

- Assertions live in the repo and run in the pipeline — **fail loudly**, don't warn into the void:
  - **Freshness**: max age of newest row per table below threshold.
  - **Row-count deltas**: today's volume within expected band vs history (catch empty/partial loads).
  - **Schema drift**: column added/removed/retyped at source → alert, don't silently coerce.
  - **Null-rate / uniqueness / referential**: required columns not null, keys unique, foreign keys resolve.
- A failing quality check blocks promotion to marts (circuit-break) rather than publishing bad data.

## Orchestration

- Model **DAG dependencies** so a task runs only after its upstreams succeed — no time-based coupling ("job B at 3am hoping A finished").
- **Retries with exponential backoff** on transient failures; cap attempts; make tasks idempotent so retries are safe.
- **Alert on failure, not on success.** Page on: task failure after retries, missed SLA/freshness, and quality-check breach. Silence success.
- Track run metadata (start/end, rows, watermark) for observability and debugging.

## Source specifics

- **MongoDB**: prefer **change streams** for near-real-time CDC; fall back to polling `updatedAt` when change streams aren't available. Watch for unbounded documents and schema variance across docs.
- **PostgreSQL**: **logical decoding / logical replication** (Debezium-style) for low-latency CDC; batch extraction on an indexed `updated_at` for simpler needs. Always read from a **replica** for extraction.
- **Shopify**: paginate with **cursor-based pagination** (not page numbers); respect the **rate limits** (REST leaky-bucket / GraphQL cost points) with backoff on 429; use bulk operations for large exports.
- **Webhook-fed tables** (Shopify/Stripe/etc.): treat webhooks as at-least-once and possibly out-of-order — dedupe by event id, and run a periodic **reconciliation sweep** (poll the API for the source of truth) to catch missed/dropped webhooks. Never treat webhooks as complete on their own.

## Warehouse modeling conventions

- Consistent naming: `stg_`/`fct_`/`dim_` (or house convention) prefixes, `snake_case`, singular/plural applied consistently.
- **Document every dataset**: description, grain (one row = ?), column meanings, and freshness/SLA. Undocumented tables rot.
- **Assign an owner** per dataset. Define the grain explicitly and test it (uniqueness on the grain key).

## Privacy

- **Tag PII columns** in the model (emails, names, phones, addresses, payment identifiers) so access and masking can be enforced.
- **Minimize**: don't pull PII into the warehouse unless a use case requires it; hash/tokenize identifiers where the raw value isn't needed.
- Enforce **retention**: define TTL per dataset and have a job that deletes/anonymizes past it. Support deletion requests (right-to-erasure) via a documented path.

## Gated decisions (see docs/02)

- Introducing a **new warehouse, orchestrator, or CDC tool** → write an ADR (options + trade-offs + rollback), await human approval.
- A **destructive backfill or migration** (overwriting/deleting historical data, reprocessing prod) → human-approved migration plan before running.
- New PII flowing to a third party / new external data destination → gated.

## Anti-patterns to flag

- Append-only loads with no dedupe key → silent duplicates.
- Full-table scans every run where incremental would work → cost + source load.
- Backfills hitting the primary prod DB unthrottled.
- Editing raw data in place → loses replayability.
- Quality checks that only warn (or don't exist) → bad data reaches dashboards.
- Alerting on success → alert fatigue, real failures missed.
- Trusting webhooks as complete with no reconciliation.
