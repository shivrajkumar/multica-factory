---
name: backend-performance
description: Diagnose and fix backend performance problems the right way — measure first, profile Node.js, tune Postgres/MongoDB, optimize APIs with pagination/compression/caching, manage queue back-pressure, and load-test to latency budgets. Use whenever a backend service is slow, a `type=performance` issue is picked up, or a perf regression is suspected.
---

# Backend Performance

Performance work is measurement work. The failure mode is optimizing the wrong thing from a guess. Measure, find the real bottleneck, fix it, measure again.

## Measure-first rule (non-negotiable)

- **Profile before optimizing.** Never change code for speed based on intuition about what's slow.
- **No perf PR without before/after numbers.** Every performance change states the metric, the baseline, the result, and how it was measured. A PR that says "should be faster" with no numbers gets bounced.
- Optimize the dominant cost (profiler's top frames / slowest queries), not the code that's easy to change.

## Node.js profiling

- **CPU / flame graphs** — use `clinic flame` or `0x` to find hot frames under a realistic load. Look for JS you own before blaming the runtime.
- **Event-loop lag** — the key Node health signal. Monitor `perf_hooks.monitorEventLoopDelay()`; rising p99 lag means something is blocking the loop (sync work, a tight CPU loop, GC pressure).
- **Memory / leaks** — take heap snapshots at intervals and diff them; a steadily growing retained set across snapshots is a leak. `clinic heapprofiler` or `--inspect` + Chrome DevTools.
- Reproduce under load, not with a single request — many problems only appear at concurrency.

## Database performance

### Postgres
- **`EXPLAIN (ANALYZE, BUFFERS)`** the real query. Read it: `Seq Scan` on a large table in a hot path = missing index; a huge gap between estimated and actual rows = stale stats (`ANALYZE`); high `Buffers` reads = not cache-resident.
- **Index selection** — index the columns in `WHERE`/`JOIN`/`ORDER BY`; composite index order = equality columns first, then range/sort. Confirm the planner actually uses it (an `Index Scan`, not a `Seq Scan`). Don't over-index — every index taxes writes.
- **N+1 detection** — one query then N per-row queries. Fix with a `JOIN`, a batched `IN (...)`, or the ORM's eager-load/dataloader. Count queries per request in tests to catch regressions.
- **Connection pooling** — size the pool to what the DB can serve, not to app concurrency. A rough ceiling is `connections ≈ (core_count * 2) + effective_spindles` per instance; use a pooler (PgBouncer) when many app instances would otherwise exhaust `max_connections`. Too large a pool degrades the DB.

### MongoDB
- **`explain("executionStats")`** — `COLLSCAN` on a hot query = missing index; check `totalDocsExamined` vs `nReturned` (want them close; a big ratio means the index isn't selective).
- **ESR index rule** — compound index field order: **E**quality first, then **S**ort, then **R**ange. Getting this order wrong forces in-memory sorts and scans.
- **Aggregation optimization** — filter (`$match`) and project (`$project`) as early as possible so later stages process fewer/smaller docs; make sure the leading `$match` can use an index; avoid unbounded `$lookup` on hot paths.

## API-level optimization

- **Payload trimming** — return only fields the client needs; drop heavy nested objects by default. Smaller payloads cut serialization, bandwidth, and client parse time.
- **Pagination enforcement** — never return an unbounded list. Enforce a max page size server-side; prefer cursor/keyset pagination over `OFFSET` for large or deep sets.
- **Compression** — gzip/brotli responses above a size threshold (typically at the proxy/CDN). Cheap latency win on JSON.
- **Caching layers with an invalidation strategy** — from cheapest to strongest:
  - HTTP caching (`Cache-Control`, `ETag`) for cacheable GETs.
  - Redis for computed/hot results. Every cache entry needs a defined **invalidation** rule — TTL and/or explicit bust on the write that changes the source. A cache you can't invalidate is a bug that serves stale data. Guard against stampedes (jittered TTLs, single-flight).
  - Decide read-through vs write-through per case and document it.

## Queues & batch processing

- **Back-pressure** — a producer faster than the consumer must slow down, not buffer unboundedly. Bound queue depth; shed or defer load when the depth/lag crosses a threshold; alert on growing backlog.
- **Batch processing** — coalesce many small operations into fewer bulk ops (bulk DB writes, batched external calls) to amortize per-op overhead. Size batches to balance throughput against latency and memory.
- Make consumers idempotent (at-least-once delivery means retries) and cap concurrency so a queue drain can't overwhelm the DB.

## Load testing

- Use **k6** or **autocannon** with **realistic scenarios** — real endpoint mix, think-time, and auth, not a single URL hammered flat out.
- Define budgets up front and assert them: **p95/p99 latency budgets** (tail latency is what users feel — never optimize only the mean) and an **error-rate threshold** (e.g. < 0.1%). The test fails if a budget is breached.
- Ramp to find the knee (where latency/errors spike) so you know your real headroom. Test against production-like data volumes; a query fast on 1k rows can die on 10M.

## Common Node anti-patterns (fix these on sight)

- **Sync fs/crypto on hot paths** — `readFileSync`, `pbkdf2Sync`, `bcrypt` sync variants block the event loop. Use async APIs or offload to a worker thread.
- **Blocking `JSON.parse`/`stringify` on huge bodies** — synchronous and CPU-heavy; cap body size, or stream-parse large payloads.
- **Unbounded `Promise.all`** — firing thousands of concurrent operations exhausts connections/memory. Cap concurrency (`p-limit` or batching).
- **Not using streams** — buffering a whole large file/response into memory instead of piping it through.

## When a fix needs architecture change — that's a gated ADR

If the fix requires a **new cache, queue, read replica, or other system-wide component**, that is an architectural decision. Stop, write an ADR (`skills/process/adr-writing`), set `needs_adr=true`, set `gate=human-approval`, move the issue to `Blocked`, tag the human approvers, and wait. Tuning existing indexes, queries, payloads, and code is normal work; introducing new infrastructure is gated.
