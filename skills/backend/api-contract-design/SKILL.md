---
name: api-contract-design
description: REST API contract conventions — resource naming, versioning, pagination/filtering/sorting, machine-readable error envelopes, idempotency, breaking-change discipline, OpenAPI, and webhooks. Use when designing or reviewing HTTP API surfaces.
---

# API Contract Design

Apply when designing, extending, or reviewing an HTTP API. The contract is a published promise — treat changes to it with care.

## Resource naming

- Nouns, plural, lowercase, hyphenated: `/user-accounts`, `/orders/{orderId}/items`.
- Use HTTP verbs for actions (`GET`/`POST`/`PATCH`/`PUT`/`DELETE`); avoid verbs in paths. For genuine non-CRUD operations, use a clearly-scoped sub-resource (`POST /orders/{id}/cancellation`).
- Nest for ownership one level deep; beyond that, prefer top-level resources with filters.
- Return correct status codes: 200/201/204, 400/401/403/404/409/422, 429, 500/503. Be consistent.

## Versioning

- Version in the URL prefix (`/v1/...`) as the default — simple and cache-friendly. Whatever you choose, be consistent across the whole surface.
- Bump the major version only for breaking changes; additive changes stay in the current version.

## Pagination, filtering, sorting

- Standardize on one pagination style:
  - **Cursor-based** for large/append-heavy collections (`?limit=50&cursor=...`) — stable under inserts.
  - Offset (`?page=&pageSize=`) only for small, stable sets.
- Return pagination metadata consistently (`nextCursor`, `total` when cheap).
- Filtering: `?status=active&createdAfter=...`. Sorting: `?sort=-createdAt,name` (leading `-` = descending). Document allowed fields; reject unknown ones.

## Error envelope

One shape for every error, with a **machine-readable code** clients can branch on (not just a human message):

```json
{
  "error": {
    "code": "USER_EMAIL_TAKEN",
    "message": "A user with this email already exists.",
    "details": [{ "field": "email", "issue": "duplicate" }],
    "requestId": "req_01H..."
  }
}
```

- `code` is a stable enum string; `message` is human-facing and may change; `details` is optional structured context. Always include the request/correlation id.

## Idempotency

- `GET`, `PUT`, `DELETE` are idempotent by definition — honor that.
- For `POST` that creates resources or triggers side effects, support an **`Idempotency-Key` header**: store the key with the response and return the original result on retry within a TTL. Critical for payments and anything a client may retry after a timeout.

## Breaking vs non-breaking changes

- **Non-breaking** (safe to ship in-version): adding an endpoint, adding an optional request field, adding a response field, adding an enum value clients are told to tolerate.
- **Breaking** (requires a new version): removing/renaming a field, changing a type, making an optional field required, tightening validation, changing status codes or error codes, changing pagination semantics.
- **Breaking a published contract is a gated architecture decision.** Do not ship it silently — surface it, provide a migration/deprecation path (sunset headers, overlap window), and get human sign-off.

## OpenAPI as the artifact

- The **OpenAPI spec is the source of truth** for the contract, kept in the repo and reviewed like code.
- Prefer a **contract-first workflow**: agree the spec, then generate/implement server types and client SDKs from it. Validate requests/responses against the schema in tests.

## Webhooks

- Deliver a versioned, signed payload (HMAC signature header) so receivers can verify authenticity. Include an event id and type.
- Design for **at-least-once delivery**: receivers must be idempotent on event id. Retry with backoff on non-2xx; document the retry schedule and provide a way to replay.
- Keep payloads small (ids + minimal data); let receivers fetch details via the API.

## Anti-patterns

- Verbs in resource paths; inconsistent pluralization.
- Free-text-only errors with no stable `code`.
- Different pagination styles across endpoints.
- Silent breaking changes; overloading 200 for errors.
- No idempotency on retryable mutations.
