---
name: shopify-storefront-qa-playwright
description: Playwright QA for Shopify storefronts — local `shopify theme dev` server as the default test target, synthetic test IDs from the repo docs, preview/QA themes when the store is required, password-protected stores, cart/AJAX assertions, checkout boundaries, SEO spot checks, and analytics event capture. Use when QA-testing a Shopify theme change locally or on a preview theme.
---

# Shopify Storefront QA with Playwright

Base Playwright discipline (selectors, isolation, waiting, evidence, flake policy) comes from `qa/e2e-web-testing` — it all applies here. This skill adds what is specific to testing a **Shopify theme change before it is live**.

## Default target: the local dev server

Most QA runs against the branch checked out locally, served by the Shopify CLI — no theme push needed:

```bash
shopify theme dev --store <store>     # serves the working tree at http://127.0.0.1:9292
```

- It renders your local files against the store's **real data** (products, collections, content) with hot reload — behaviorally equivalent to a preview theme for the large majority of changes.
- Point Playwright at `http://127.0.0.1:9292`. If the server goes stale (`EADDRINUSE`, 401s, blank renders), kill it (`pkill -f "shopify theme dev"`) and relaunch — don't debug a stale server as if it were the code.
- Confirm you're testing the right code: the served theme is whatever branch/working tree the server was started from — `git branch --show-current` before trusting results.
- Read the repo's own docs first (`CLAUDE.md`, `docs/` — e.g. `docs/shopify-automation-context.md`): store URL, environment toggles, analytics endpoints, and known traps live there and override anything generic here.

## Synthetic test IDs — how to reach stateful pages

Pages that render per-user state (assessment/result pages and similar) need a **synthetic ID** in the URL, e.g. `/pages/<result-page>?id=<synthetic-id>`. Without one the page has nothing to render and any "it's broken" conclusion is meaningless.

- **The synthetic ID and the caseId are two different UUIDs — never conflate them.** The synthetic ID is only the lookup key in the URL; the page's JS uses it to fetch the user's result from the backend API, and the **caseId arrives in that API response** (e.g. `User_Analysis.case_id`). Cohort/A-B gating keys off the *caseId* (usually its first hex character) — the synthetic ID's own characters tell you nothing about cohort.
- **To learn a synthetic ID's cohort, observe the API call**: capture the result-fetch request in Playwright's network log and read the `case_id` from the response, or read `localStorage.getItem('caseId')` after load. Re-verify instead of trusting a stale mapping — an ID's underlying data can change.
- **Look them up before hunting**: the repo documents known-good IDs (this team: `docs/testing-synthetic-ids.md`) mapped per page, resolved case_id prefix, cohort, and environment. Use the documented default for the page under test.
- IDs are **environment-specific** (PROD vs DEV API): an ID minted against one API 400s on the other. If a page errors with a synthetic ID, check the file's `ENV`/API config against the ID's environment before debugging the page.
- When you derive a new working ID during a session, **add it to the repo's synthetic-ID doc** (page, resolved case-id prefix, cohort, DEV/PROD) so the next run doesn't re-derive it. Never record names/emails/phones from API responses — IDs and cohort metadata only.
- Needed ID doesn't exist and can't be derived → that's a blocker to raise (`blocked_reason`), not a license to skip the page.

## When the store is actually required: the QA preview theme

Push a QA theme (named `<INITIALS>[<feature>]`, see `frontend/shopify-theme-release-workflow`) only when the change needs the real store: admin-side settings/content entry by others, app blocks, checkout-adjacent behavior, shareable/cross-device review, or product wants to click through. Pre-publish QA never runs against the live theme.

- Load any URL with `?preview_theme_id=<THEME_ID>` once; Shopify sets a preview cookie and subsequent navigations stay on that theme within the session.
- **Assert the theme at the start of every run** — a lost cookie silently drops you onto the live theme and every result becomes meaningless:

```ts
await page.goto(`${BASE}/?preview_theme_id=${themeId}`);
const theme = await page.evaluate(() => (window as any).Shopify?.theme);
expect(String(theme.id)).toBe(themeId);   // hard-fail the suite if not
```

- Keep `themeId` in config/env per run — read it from the issue's `theme_id` metadata, don't hardcode.
- The preview bar Shopify injects on preview themes can overlap the bottom of the viewport — account for it before declaring a sticky-footer bug, and dismiss/ignore it in screenshots where possible.

## Password-protected storefronts

If the store (or a dev store) has storefront password protection, unlock once in a setup step and reuse the state:

```ts
// setup project
await page.goto(`${BASE}/password`);
await page.getByLabel('Enter store password').fill(process.env.STORE_PASSWORD!);
await page.getByRole('button', { name: /enter/i }).click();
await page.context().storageState({ path: 'auth/storefront.json' });
```

Never commit the password; it comes from env/secret storage.

## Cart and AJAX assertions

Shopify's AJAX API gives you ground truth without scraping the DOM:

- `GET /cart.js` — current cart state (items, quantities, prices). Assert cart contents through this after UI actions, not by parsing the drawer markup.
- After an add-to-cart click, wait for the `POST /cart/add.js` response and assert its status + payload before asserting UI state.

```ts
const [res] = await Promise.all([
  page.waitForResponse(r => r.url().includes('/cart/add') && r.ok()),
  page.getByRole('button', { name: 'Add to cart' }).click(),
]);
const cart = await (await page.request.get(`${BASE}/cart.js`)).json();
expect(cart.item_count).toBe(1);
```

## Checkout boundary — read twice

- **Never complete a real order against a live payment gateway.** On the production store, QA stops at reaching checkout with the correct line items, prices, and discounts visible.
- Full checkout completion is only allowed on a store/gateway in test mode (Shopify's Bogus gateway or a gateway's documented test cards) — and even then, tag the order and clean up.
- Discount codes, shipping rates, and payment steps that must be verified on production are verified visually up to (not through) payment.

## Template coverage

A theme change rarely affects only one page. Cover the storefront's template matrix for the surfaces the change touches: home, collection (with filters/pagination), product (each affected product template), cart page + drawer, and any custom landing/page templates involved. A section edited in a shared snippet must be spot-checked on every template that renders it.

## SEO spot checks (every public page touched)

On each affected template, assert: exactly one `<title>` with expected content, one meta description, one canonical `<link>` pointing at the clean URL, and that every `application/ld+json` block parses as valid JSON. Deep SEO review belongs to `frontend/shopify-seo-audit`; QA's job is catching regressions:

```ts
for (const block of await page.locator('script[type="application/ld+json"]').all()) {
  expect(() => JSON.parse(blockText)).not.toThrow();
}
```

## Analytics events

Every QA pass on a change that touches (or renders near) tracking code includes an event-capture pass — see `qa/analytics-event-validation` for the interception patterns and the per-event assertions. Missing, malformed, or duplicated events are bugs, filed like any functional failure.

## The two QA passes

The release workflow requires QA twice (see `frontend/shopify-theme-release-workflow`):

1. **Feature pass** — acceptance criteria, before product sign-off. On the local dev server by default; on the QA theme when one was required.
2. **Post-merge regression pass** — after the latest live code is merged into the branch. Re-run the feature's criteria plus a regression sweep of merge-touched surfaces (settings-driven sections and JSON templates are the usual casualties). Same target rules: local by default, re-pushed QA theme if one exists.

Both passes produce per-criterion evidence comments; open each with the target check (branch check locally, theme-id assertion on a preview theme).
