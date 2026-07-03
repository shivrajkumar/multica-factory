---
name: shopify-theme-and-app-dev
description: Conventions for Shopify theme development (Liquid, sections/blocks, theme app extensions) and app development (Remix template, session tokens, webhooks, Admin/Storefront GraphQL, checkout extensibility). Use when building or reviewing Shopify themes, apps, or storefront integrations.
---

# Shopify Theme & App Development

Apply when working on Shopify themes or apps. Respect platform budgets, versioning, and review requirements — these are gating constraints, not suggestions.

## Theme development

- Use **Online Store 2.0**: JSON templates composed of **sections** and **blocks**. Make sections reusable and merchant-configurable via `{% schema %}` settings; avoid hardcoding content.
- Write Liquid defensively: guard for nil (`{{ product.title | default: '' }}`), paginate collections, and avoid N+1 loops over large sets.
- Use **theme app extensions** (app blocks) so merchants add app UI without editing theme code. Never inject via `asset_url` script tags where an app block fits.
- Load JS deferred/async; use `{% render %}` (isolated scope) over deprecated `{% include %}`.
- **Performance budget:** protect the Lighthouse/Web Vitals score Shopify surfaces to merchants. Lazy-load images (`loading="lazy"`, responsive `srcset` via `image_url`), minimize render-blocking assets, and avoid heavy third-party scripts. Measure before/after.
- Localize with `{{ 'key' | t }}` and locale files; never hardcode user-facing strings.

## App development

- Scaffold with the **Shopify Remix app template**. It wires OAuth, session storage, and App Bridge.
- Authenticate embedded requests with **session tokens** (App Bridge), not cookies. Use `authenticate.admin(request)` on every loader/action; never trust client-supplied shop/user identity.
- Use **Polaris** for embedded admin UI and App Bridge for navigation/toasts/resource pickers so the app feels native in admin.

### Webhooks

- Register webhooks for the events you rely on (orders, app/uninstalled, GDPR mandatory topics).
- **Verify the HMAC** on every webhook before processing.
- Make handlers **idempotent** — Shopify can deliver duplicates and retries. Key on the webhook/event id or a natural key and no-op on repeats.
- Respond fast (2xx) and offload heavy work to a queue; slow handlers get retried and can be disabled.

```ts
export const action = async ({ request }) => {
  const { topic, shop, payload } = await authenticate.webhook(request);
  await enqueueIdempotent(payload.id, () => process(topic, shop, payload));
  return new Response();
};
```

### GraphQL Admin API & versioning

- Prefer the **GraphQL Admin API**; request only the fields you need and handle pagination via cursors.
- **Pin an explicit API version** (e.g. `2025-01`) in every call. Shopify releases quarterly and supports each version ~12 months.
- Track the **deprecation cadence**: subscribe to changelogs, watch deprecation headers, and schedule upgrades before versions sunset. Never float on "latest."
- REST is legacy for most resources — use GraphQL for new work.

### Rate-limit handling

- GraphQL uses a **calculated query-cost / leaky-bucket** model; REST uses a request bucket. Read `extensions.cost`/`throttleStatus` (GraphQL) or `Retry-After` (REST).
- Implement exponential backoff with jitter on `THROTTLED`/429, and shrink query cost (fewer fields, smaller page size) rather than hammering.

## Storefront API (headless)

- Use the **Storefront API** for headless/custom storefronts with delegate/public access tokens scoped minimally.
- Cache read queries; never expose Admin API credentials to the client.

## Checkout extensibility

- Customize checkout only via **checkout UI extensions** and **Functions** — editing `checkout.liquid` is deprecated and unavailable on newer plans.
- Respect the sandboxed extension model: no arbitrary network access beyond allowed endpoints, limited APIs, and performance limits. Design within these constraints; don't assume full DOM/JS access.

## App review & compliance basics

- Implement the mandatory **GDPR webhooks** (`customers/data_request`, `customers/redact`, `shop/redact`).
- Request the **minimum OAuth scopes**; unused scopes fail review.
- Meet performance, embedding (App Bridge), and billing-API requirements before submitting. Provide clear install/uninstall behavior (clean up data on `app/uninstalled`).
