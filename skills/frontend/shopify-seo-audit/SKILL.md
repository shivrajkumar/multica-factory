---
name: shopify-seo-audit
description: Shopify/Liquid-specific SEO — titles/meta/canonical in theme code, JSON-LD written in Liquid, robots.txt.liquid, URL redirects on handle changes, collection/filter/pagination canonicalization, markets/hreflang, and a runtime verification checklist. Use when writing or reviewing SEO-affecting Shopify theme code or auditing a storefront's SEO.
---

# Shopify SEO Audit

Platform-agnostic SEO rules live in `frontend/seo-standards` — they apply in full. This skill is the Shopify/Liquid layer: where those rules are implemented in a theme, what Shopify handles for you, and the platform-specific ways themes break SEO. Treat any regression here like a functional bug; rankings lost to a bad release take months to recover.

## Titles and meta in Liquid

- `theme.liquid`'s `<head>` renders `{{ page_title }}` and `{{ page_description }}` — these come from the resource's SEO fields in admin, so **don't hardcode or double-suffix** (`{{ page_title }} — Brand` when admin titles already carry the brand yields "X — Brand — Brand").
- Support per-template overrides via section/theme settings or metafields for pages where the admin SEO fields aren't enough (landing pages, campaign templates).
- Always escape: `{{ page_description | escape }}`. Unescaped quotes in a product description silently truncate the meta tag.
- Social meta (OG/Twitter) belongs in one snippet (e.g. `snippets/social-meta.liquid`) rendered once from `theme.liquid` — audit for themes that render it twice (theme + app or theme + section).

## Canonical URLs

- Shopify exposes the correct canonical as `{{ canonical_url }}` — use it, don't rebuild URLs by hand. It already strips variant params on products and resolves collection-scoped product URLs (`/collections/x/products/y` → `/products/y`).
- Verify `<link rel="canonical" href="{{ canonical_url }}">` appears exactly once, in `theme.liquid`, not per-section.
- Filtered/sorted collection URLs (`?filter.v.option.color=`, `?sort_by=`) must canonicalize to the clean collection URL — `canonical_url` does this; a theme that hand-builds canonicals from `request.path + request.query` is a finding.
- Paginated collections: page 2+ canonicalizes to itself (with `?page=n`), not to page 1. Shopify's default is correct; hand-rolled canonicals often break this.

## Structured data (JSON-LD) in Liquid

- Emit JSON-LD from Liquid with real object data, and make it **parse-proof**: every string through `| json` (never bare `{{ product.title }}` inside a JSON block — one quote in a title breaks the whole page's structured data).

```liquid
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": {{ product.title | json }},
  "image": {{ product.featured_image | image_url: width: 1200 | prepend: "https:" | json }},
  "offers": {
    "@type": "Offer",
    "price": {{ product.selected_or_first_available_variant.price | divided_by: 100.0 | json }},
    "priceCurrency": {{ cart.currency.iso_code | json }},
    "availability": "{% if product.available %}https://schema.org/InStock{% else %}https://schema.org/OutOfStock{% endif %}"
  }
}
</script>
```

- Match type to template: `Product` + `Offer` (+ `AggregateRating` only when reviews really render) on product pages, `BreadcrumbList` on nested pages, `Organization`/`WebSite` once in the layout, `Article` on blog posts.
- Price/availability in the markup must come from the same Liquid objects the visible page renders — drift between the two risks manual penalties.
- **Watch for duplicates from apps**: review apps and SEO apps commonly inject their own `Product` JSON-LD. Two conflicting `Product` blocks on one page is a finding — pick one owner.
- Validate every change with Google's Rich Results Test (or at minimum, assert it parses and the required fields are present).

## robots.txt.liquid and sitemap

- Shopify auto-generates `sitemap.xml` and a sane default `robots.txt`. Customization goes through `templates/robots.txt.liquid` **extending the default** (loop `robots.default_groups` and append) — never replace it wholesale.
- Never block `/cdn/`, CSS/JS, or the sitemap. Do keep default blocks for cart/checkout/search/account paths.
- You cannot exclude individual pages via the sitemap on Shopify — hide a page with the `seo.hidden` metafield (sets noindex + drops it from the sitemap).

## Redirects on handle changes

- **Every handle (slug) change needs a URL redirect** created in the same change — admin ▸ Navigation ▸ URL Redirects, or `shopify` CLI/Admin API for bulk. Shopify offers the redirect checkbox when a handle changes in admin; code/CSV-driven changes don't get that safety net, so audit for it.
- Collapse chains (old→older→current ⇒ old→current). Shopify redirects are 301s; there is no 302 option, so never use a URL redirect for anything temporary.
- Deleting a product/page/collection with backlinks or traffic requires a redirect to the closest live equivalent, decided before deletion.

## Markets, locales, hreflang

- With Shopify Markets/multiple locales, Shopify emits hreflang alternates automatically for localized URLs — verify they appear and point at real localized content, and don't add a hand-rolled hreflang block on top.
- Localized content must actually be translated; boilerplate-identical alternates are worse than none.

## Performance (Core Web Vitals)

CWV budget rules from `frontend/frontend-performance` and `frontend/shopify-theme-and-app-dev` apply: responsive images via `image_url` + `srcset` + `loading="lazy"` (but **never** lazy-load the LCP/hero image), defer non-critical JS, and audit app-injected scripts — apps are the usual CWV killer on Shopify. Measure before/after on the QA theme.

## Runtime verification checklist

On the QA theme (see `qa/shopify-storefront-qa-playwright` for mechanics), for each affected template assert:

1. Exactly one `<title>`, one meta description, one canonical — with expected values.
2. Every `application/ld+json` block parses; required fields present; no duplicate `Product` blocks.
3. `noindex` present only where intended (search, preview-only, hidden pages) — and **never** on indexable templates.
4. Status codes: changed/removed URLs 301 to the right target; no redirect chains; no soft-404s (200 with empty content).
5. OG/Twitter tags present once with absolute image URLs.

Preview themes aren't indexed, so audit the **markup**, not indexation state; re-verify the live theme after publish for anything redirect- or robots-related.
