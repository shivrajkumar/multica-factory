---
name: mongodb-schema-design
description: MongoDB data modeling — embed vs reference decisions driven by access patterns, document schema versioning, index strategy (ESR), aggregation, transactions and their limits, and safe schema migrations. Use when designing collections, indexes, or queries in MongoDB.
---

# MongoDB Schema Design

Apply when modeling data, adding indexes, or writing queries against MongoDB. Model for how the data is **read and written**, not how it looks on a whiteboard.

## Access patterns first

Before choosing a shape, enumerate the queries: what is fetched together, how often, filtered by what, updated how. The schema serves those patterns.

## Embed vs reference

**Embed** when:
- Data is accessed together with its parent and has a bounded size.
- It's owned by the parent and doesn't need independent querying (e.g. an order's line items, an address).
- The child has a one-to-few relationship and low update churn.

**Reference** when:
- The related set is unbounded or large (one-to-many/many, e.g. a user's events).
- The entity is queried on its own or shared across parents.
- It updates frequently and independently (avoid rewriting a huge parent doc).

Rule of thumb: *embed for containment and read locality; reference for independence and unbounded growth.* You can duplicate a few frequently-read fields (denormalize) to avoid a join — accept the update cost and keep it consistent.

## Schema versioning in documents

Store a `schemaVersion` field on documents. Application code reads any supported version and can lazily upgrade on write. This makes the expand-migrate-contract migration (below) safe without a big-bang rewrite.

```js
{ _id, schemaVersion: 3, name, ... }
```

## Index strategy

- Every query that runs in production should be backed by an index. Verify with `explain('executionStats')` — look for `IXSCAN`, not `COLLSCAN`, and a low `totalDocsExamined`/`nReturned` ratio.
- **ESR rule** for compound indexes: fields used for **E**quality first, then **S**ort, then **R**ange.

```js
db.orders.createIndex({ customerId: 1, createdAt: -1, total: 1 }); // eq: customerId, sort: createdAt, range: total
```

- Aim for **covered queries** (index contains all projected fields) on hot paths.
- Prune unused indexes — each one taxes every write. Use partial/sparse indexes for optional fields; TTL indexes for expiring data.

## Aggregation pipelines

- Filter early: `$match` and `$project` before `$group`/`$lookup` to shrink the working set and hit indexes.
- `$lookup` is a join — use sparingly on large collections; often a modeling change (embedding/denormalizing) is better.
- Watch the memory limit on blocking stages; allow disk use only when justified. Profile with `explain`.

## Transactions and their limits

- Multi-document transactions exist (on replica sets/sharded clusters) but are **not** the default tool. They add latency and lock contention.
- Prefer designing so a single document is the atomic unit (embedding related data that must change together). Reach for a transaction only when a write must span documents/collections atomically.
- Keep transactions short; long ones risk write conflicts and abort under load.

## Schema migrations (expand-migrate-contract)

Never rewrite all documents in a blocking step. Three phases:

1. **Expand** — deploy code that writes the new shape and reads both old and new.
2. **Migrate** — backfill existing documents in batches (bump `schemaVersion`), off the hot path.
3. **Contract** — once all docs are migrated, remove old-shape read/write code and the old fields.

Backfills run in bounded batches with throttling; never a single unindexed `updateMany` over the whole collection during peak.

## Anti-patterns

- **Unbounded arrays** — embedding a set that grows without limit (events, comments) blows the 16 MB doc cap and slows every read. Reference instead.
- **Massive documents** read in full to use one field.
- **Treating Mongo like SQL** — heavy normalization with many `$lookup`s across collections; modeling per-table instead of per-access-pattern.
- Adding indexes blindly (write amplification) or running queries with no supporting index.
- Big-bang migrations with `updateMany` over the entire collection.
