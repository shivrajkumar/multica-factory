---
name: api-testing
description: Contract-level API testing against the OpenAPI/documented contract — status codes, error-envelope shape, validation fuzzing, a per-endpoint authz matrix, idempotency, pagination, with supertest for in-process NestJS/Express and newman/HTTP for deployed environments. Use when testing a `stack=backend-nestjs` or `stack=backend-express` endpoint.
---

# API Testing

Test the API against its **contract** (the OpenAPI spec / documented interface), not against whatever the current implementation happens to return. The contract is the promise clients depend on; your job is to catch where the code breaks that promise. Every check below maps to a clause in the spec.

## What to assert on every endpoint

**Status codes.** The exact code for each outcome: `200`/`201`/`204` on success as specified (a create returns `201`, not `200`), `400` for validation, `401` unauthenticated, `403` unauthorized, `404` missing, `409` conflict, `422` where the contract uses it. Assert the specific code, never just "not 500".

**Error-envelope shape.** Errors must match the documented structure — same fields (`code`, `message`, `details`, `traceId`, whatever the contract defines), same shape for every error. A misshapen error body breaks every client's error handling. Assert the envelope, not just the status.

**Validation rejections — fuzz the inputs.** For each field, drive the negative cases the contract implies:
- **Required**: omit each required field → documented `400`/`422` naming the field.
- **Type**: send wrong types (string for number, array for object) → rejected, no coercion surprises.
- **Boundary**: below-min, at-min, at-max, above-max lengths/values; empty string; oversized payload.
- Confirm the rejection **does not leak** stack traces or internal messages.

## Authz matrix — the highest-value API test

For each endpoint, build a matrix of **every role × every resource** and assert allowed/denied **exactly as the contract specifies**:

| Role | Own resource | Other's resource | Admin resource |
|---|---|---|---|
| anonymous | 401 | 401 | 401 |
| user | 200 | 403 | 403 |
| admin | 200 | 200 | 200 |

The dangerous cell is "user reading/mutating another user's resource" — it must be `403`/`404`, never `200`. Broken object-level authorization is the most common serious API bug; test it on every resource-scoped route, not a sample.

## Idempotency

For mutations that claim idempotency (or use an idempotency key), send the same request twice and assert the second call does not double-charge, double-create, or double-send — same result, single side effect. For `PUT`/`DELETE`, assert repeat calls are safe (`DELETE` twice → `204`/`404`, not `500`).

## Pagination correctness

- Page/limit honored; `limit` boundary (0, max, over-max) handled per contract.
- No duplicated or skipped items across page boundaries.
- Total count / `hasMore` / cursor accurate; stable ordering; last page and empty result behave.

## Response-time sanity

Assert a coarse threshold per endpoint (e.g. p95 under the documented budget) to catch a pathological regression — a query that silently went O(n²). This is a sanity check, not a load test.

## Tooling — pick by target

- **In-process (NestJS / Express)** — `supertest` against the app instance. Fast, runs in CI, no network, ideal for the validation/authz/idempotency matrices.

```ts
await request(app.getHttpServer())
  .patch(`/orders/${otherUsersOrder}`)
  .set('Authorization', bearer(userToken))
  .send({ status: 'cancelled' })
  .expect(403);
```

- **Deployed environment** — `newman` (Postman collections) or raw HTTP for smoke/contract checks against staging/prod-like. Catches env/config/gateway issues supertest can't (CORS, auth proxy, TLS).

## Seed & teardown discipline

Seed exactly the data a test needs (fixtures/factories), use unique identifiers so parallel tests don't collide, and tear down or use transactional rollback so runs are repeatable. Never assert against data left by a prior run.

## Anti-patterns

- Asserting "status < 500" instead of the exact contract code.
- Skipping the cross-tenant authz cell (`user` → other user's resource).
- Testing only the happy body; never fuzzing required/type/boundary.
- Ignoring the error-envelope shape.
- Tests that depend on pre-existing shared data.
- Treating a mutation as tested without an idempotency check.

## Final step

Run the matrices, capture request/response evidence for failures, file bugs with the captured request+response (see `bug-report-standards`), and attach passing evidence to the issue before it advances toward `Done`.
