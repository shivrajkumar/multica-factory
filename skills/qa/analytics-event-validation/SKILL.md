---
name: analytics-event-validation
description: Validating analytics events two ways — statically in code (dataLayer/gtag/fbq/Shopify Web Pixels emit sites checked against the tracking plan) and at runtime with Playwright network interception (GA4, GTM, Meta Pixel payload assertions). Use when reviewing tracking code in a PR or QA-verifying that events fire correctly on a storefront.
---

# Analytics Event Validation

Events are a product surface: a missing `add_to_cart` corrupts every funnel and ad-spend decision downstream, silently. Validate every tracking-adjacent change **twice** — once in the code (review time) and once on the running storefront (QA time). One without the other misses whole failure classes: code review can't see a GTM container swallowing an event; runtime capture can't see the consent guard you deleted.

The tracking plan (see `data/analytics-instrumentation`) is the contract both validations check against. No plan entry for an event → the finding is "undocumented event", not "looks fine".

## Part 1 — In-code validation (review time)

Locate **every emit site** in the diff and its blast radius. On a Shopify theme, events leave through a handful of doors — check them all, not just the one the PR edited:

- `dataLayer.push({...})` in Liquid templates/sections/snippets (GTM)
- `gtag('event', ...)` direct GA4 calls
- `fbq('track', ...)` Meta Pixel
- Shopify **Customer Events / Web Pixels** (`analytics.subscribe(...)` in pixel sandboxes)
- **First-party/custom tracking endpoints** — hand-rolled `fetch`/XHR helpers posting to the team's own event relay (e.g. a Moengage relay like `eventMoengageWeb`; check the repo docs for the endpoint and helper names — helpers like `fireEvent`/`fireProductEvent` are often duplicated per file with diverging payloads)
- Platform-injected events (Shopify's own `page_viewed`, checkout events) that overlap with hand-rolled ones

For each emit site, verify against the plan:

1. **Name** matches the plan exactly (`object_action`, snake_case — `product_viewed`, not `viewProduct`).
2. **Properties**: all required props present, types stable, enums not free text, money as number + `currency`, no PII ever (no email/phone/name in any param).
3. **Trigger** fires exactly when the plan says — and **once**. The classic theme bug: the same event pushed from `theme.liquid` *and* from a section rendered on the same template. Search for the event name repo-wide before approving a new emit site.
   - **Variant parity**: when two UI variants of "the same" action exist (old vs new card layout, control vs experiment cohort), diff the exact event names and payloads fired at each interaction stage between the two code paths. "Both fire an event" is not parity — one calling a leaner helper with less data, or firing at confirm instead of first click, is a real drift bug.
4. **Consent-guarded**: the emit path respects the consent state (Shopify Customer Privacy API / the site's CMP). A push that fires pre-consent in regulated regions is a finding.
5. **Template coverage**: if the trigger exists on multiple templates (e.g. add-to-cart on product page, quick-add on collection, cart drawer upsell), every path emits — with the same schema.

In-code validation is the PR reviewer's and developer's job; findings block the PR like any correctness bug.

## Part 2 — Runtime validation (QA time, Playwright)

Capture what actually leaves the browser. Intercept the vendor endpoints and assert per event: **fired, fired once, correct name, correct payload**.

```ts
// Collector for GA4 hits (gtag or GTM-routed)
const ga4Events: Record<string, string>[] = [];
page.on('request', req => {
  const url = req.url();
  if (url.includes('/g/collect')) {                    // GA4
    const p = new URL(url).searchParams;
    ga4Events.push({ name: p.get('en') ?? '', ...Object.fromEntries(
      [...p].filter(([k]) => k.startsWith('ep.') || k.startsWith('epn.'))) });
  }
});

// Meta Pixel
const fbEvents: string[] = [];
page.on('request', req => {
  if (req.url().includes('facebook.com/tr')) {
    fbEvents.push(new URL(req.url()).searchParams.get('ev') ?? '');
  }
});

// ... perform the user action ...
await page.getByRole('button', { name: 'Add to cart' }).click();
await page.waitForRequest(r => r.url().includes('/g/collect') &&
  new URL(r.url()).searchParams.get('en') === 'add_to_cart');

const adds = ga4Events.filter(e => e.name === 'add_to_cart');
expect(adds).toHaveLength(1);                          // exactly once — dupes are bugs
expect(adds[0]['ep.currency']).toBe('INR');
expect(Number(adds[0]['epn.value'])).toBeGreaterThan(0);
```

First-party endpoints get the same treatment — capture the POST and assert the **exact JSON payload**, not just that a request happened:

```ts
const trackedEvents: any[] = [];
page.on('request', req => {
  if (req.url().includes('eventMoengageWeb')) {        // this team's relay — endpoint name per repo docs
    trackedEvents.push(JSON.parse(req.postData() ?? '{}'));
  }
});
// ...action...
const clicks = trackedEvents.filter(e => e.eventName === 'delete_product_clicked');
expect(clicks).toHaveLength(1);
expect(clicks[0]).toMatchObject({ caseID: expect.any(String), productName: expect.any(String) });
```

Practical rules:

- **Batching:** GA4 can batch multiple events into one `/g/collect` POST — parse the request body lines as well as the URL when a POST carries a payload.
- **GTM indirection:** if events route through GTM, assert the *outbound vendor hit* (GA4/Meta), not the `dataLayer.push` — the push proves intent, the hit proves delivery. `page.evaluate(() => window.dataLayer)` is still useful to diagnose *where* a lost event died.
- **Consent states:** run the capture twice where consent applies — pre-consent (assert the event does NOT fire) and post-consent (assert it does).
- **Dedup window:** navigations and SPA-ish section reloads re-fire page events; assert counts within a scoped action, not across the whole session.
- **Ad blockers/shields off** in the test browser context, obviously — you're testing the site, not the blocker.

## Standard Shopify storefront checkpoints

For any storefront change, this is the minimum event matrix worth capturing (names per your tracking plan):

| User action | Expected events |
|---|---|
| Land on any template | page view (once), template-specific view (`view_item`, `view_item_list`) |
| Product page load | `view_item` with item id/name/price/currency |
| Add to cart (all paths: PDP, quick-add, drawer) | `add_to_cart` with correct item + qty |
| Reach checkout | `begin_checkout` |
| Purchase | `purchase` — **test-mode stores only**; on production, verify via gateway-safe steps or server-side event logs |

## Failure policy

A missing, malformed, duplicated, unconsented, or undocumented event found in QA is filed as a bug (`type=bug`) with the capture evidence (the request log per browser), priority matched to funnel impact — a broken `purchase`/`add_to_cart` event is `high`, not cosmetic. The issue under test does not pass QA with an open event bug any more than with a functional one.
