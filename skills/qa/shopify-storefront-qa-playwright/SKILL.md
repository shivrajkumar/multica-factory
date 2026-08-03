---
name: shopify-storefront-qa-playwright
description: Playwright QA for Shopify storefronts — driving unpublished/preview themes (preview_theme_id), asserting you're on the right theme, password-protected stores, cart/AJAX assertions, checkout boundaries, SEO spot checks, and analytics event capture. Use when QA-testing a Shopify theme before publish or re-testing after a live-code merge.
---

# Shopify Storefront QA with Playwright

Base Playwright discipline (selectors, isolation, waiting, evidence, flake policy) comes from `qa/e2e-web-testing` — it all applies here. This skill adds what is specific to testing a **Shopify storefront on an unpublished QA theme**.

## Target the QA theme — and prove it

Pre-publish QA always runs against the unpublished QA theme (named `<INITIALS>[<feature>]`, see `frontend/shopify-theme-release-workflow`), never the live theme.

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

1. **Feature pass** — acceptance criteria on the QA theme, before product sign-off.
2. **Post-merge regression pass** — after the latest live code is merged in and re-pushed to the same theme. Re-run the feature's criteria plus a regression sweep of merge-touched surfaces (settings-driven sections and JSON templates are the usual casualties).

Both passes produce per-criterion evidence comments; the theme-id assertion opens both.
