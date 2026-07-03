---
name: nextjs-app-router-patterns
description: Conventions for the Next.js 15+ App Router — server/client component boundaries, data fetching and caching, server actions, rendering strategy, and metadata. Use when building or reviewing App Router routes, layouts, or data-loading code.
---

# Next.js App Router Patterns

Apply when working in a Next.js 15+ `app/` directory. Default to the server; push the client boundary as far out to the leaves as possible.

## Routing conventions

- File roles: `layout.tsx` (shared shell, persists across navigation), `page.tsx` (route UI), `loading.tsx` (Suspense fallback), `error.tsx` (error boundary, must be a Client Component), `not-found.tsx`, `route.ts` (route handler / API).
- Route groups `(marketing)` organize without adding a URL segment. Use them to give sections distinct layouts.
- Dynamic segments `[id]`, catch-all `[...slug]`, optional `[[...slug]]`. Parallel `@slot` and intercepting `(.)` routes for modals/dashboards.
- Layouts nest and preserve state; don't recreate providers at every level — put global providers once, near the root, in a thin Client Component.

## Server vs client components

- **Server Components are the default.** They can be async, fetch data, and access server-only resources. No hooks, no browser APIs, no event handlers.
- Add `'use client'` only at the leaf that needs interactivity (state, effects, event handlers, browser APIs). Everything imported by that file becomes client too — keep the boundary small.
- Pass server-fetched data down as props into small client leaves. Do not convert a whole page to client just to add one button.
- Server Components can render Client Components; Client Components can render Server Components only via `children` props, not by importing them.

## Data fetching & caching

- Fetch in Server Components with `async`/`await`. Co-locate the fetch with the component that needs the data; Next dedupes identical requests in a render pass.
- Control caching explicitly on `fetch`:

```tsx
// Cached (default is uncached in Next 15 — be explicit)
await fetch(url, { cache: 'force-cache' });
// Revalidate on a timer (ISR-like)
await fetch(url, { next: { revalidate: 3600 } });
// Always fresh
await fetch(url, { cache: 'no-store' });
```

- Tag data and revalidate on demand: `fetch(url, { next: { tags: ['product'] } })` then `revalidateTag('product')` after a mutation.
- Note: Next 15 defaults `fetch` and route handlers to uncached. State caching intent explicitly rather than relying on version defaults.

## Server actions vs route handlers

- **Server actions** (`'use server'`) for mutations invoked from your own UI — form submits, button actions. They integrate with `revalidatePath`/`revalidateTag` and progressive enhancement.
- **Route handlers** (`route.ts`) for public/webhook/third-party HTTP endpoints, non-form clients, or when you need full control over the `Response`.
- Validate and authorize inside every server action — they are public endpoints. Never trust the client.

```tsx
'use server';
export async function updateName(formData: FormData) {
  const parsed = schema.parse(Object.fromEntries(formData));
  await requireUser();
  await db.user.update(...);
  revalidateTag('user');
}
```

## Rendering strategy (SSR / ISR / CSR)

- **SSR (dynamic)** — per-request data, personalization, auth-gated content.
- **ISR** — mostly static content that changes periodically; use `revalidate`.
- **SSG** — content known at build time (docs, marketing).
- **CSR** — highly interactive, client-only surfaces (editors, dashboards behind auth) where SEO doesn't matter.

> **ADR gate:** Choosing the rendering strategy for a whole new surface/route tree is an architectural decision. Do not silently pick it — record the choice and rationale in an ADR and get sign-off. Per-component client boundaries inside an already-decided surface are routine and don't need an ADR.

## Metadata & SEO

- Export static `metadata` or async `generateMetadata` from `layout`/`page`. Set canonical URLs, Open Graph, and title templates in the root layout.
- Use `generateStaticParams` for known dynamic routes to pre-render.
- Add `sitemap.ts`/`robots.ts`. Use next/image and next/font for LCP and CLS.

## Common mistakes to flag

- Fetching on the client (`useEffect` + `fetch`) data the server could have rendered → move to a Server Component.
- Importing server-only code (db client, secrets) into a Client Component → mark modules `import 'server-only'` to catch this at build.
- Marking a whole page `'use client'` for one interactive widget → push the boundary to the widget.
- Hydration mismatches from `Date.now()`, `Math.random()`, or `window` during render → gate on `useEffect`/mounted, or render server-consistent values.
- Relying on implicit caching defaults → set `cache`/`revalidate` explicitly.
- Reading `searchParams`/`cookies`/`headers` and expecting the route to stay static → these opt the route into dynamic rendering.
