---
name: code-review-frontend
description: What to actually check in React, Next.js, React Native/Expo, and Shopify frontend diffs — hooks correctness, component boundaries, rendering/list performance, state scope, accessibility, bundle impact, and test quality. Use when reviewing a PR whose issue carries `stack=frontend-react`, `stack=frontend-nextjs`, `stack=mobile-react-native`, or `stack=shopify`.
---

# Frontend Code Review

Apply this after the shared `pr-review-protocol` (intent + gate check done). Here you review the frontend lines. Use the severity taxonomy from that skill: blocking = correctness/security, should-fix = maintainability/perf with evidence, nit = style.

## Hooks correctness (React / Next / RN)

- **Dependency arrays**: every value read inside `useEffect`/`useMemo`/`useCallback` that can change must be in the deps. A missing dep is a stale-closure bug (blocking if it drives visible/behavioral state); an over-broad dep is a should-fix (extra renders/effects).
- **Stale closures**: event handlers or async callbacks capturing an old prop/state value. Look for setState based on a captured value instead of the updater form `setX(prev => …)`.
- **Effects that should be derived state**: `useEffect` that just recomputes state from props → replace with a computed value during render. Effects that sync two state variables are a smell.
- **Effects that should be event handlers**: work that belongs in the user action, not in an effect reacting to it.
- **Conditional/looped hooks**: hooks must run unconditionally at the top level. Any hook inside a condition/loop/early-return is blocking.
- **Cleanup**: subscriptions, timers, listeners, aborts must be returned/cleared from the effect. Missing cleanup = leak.

## Server / client boundaries (Next.js App Router)

- `"use client"` placed as low in the tree as possible — a client boundary high up drags children into the client bundle.
- No server-only secrets, `fs`, or DB clients imported into a client component.
- Server Components must not use hooks/`useState`/browser APIs.
- **Hydration risk**: `Date.now()`, `Math.random()`, `window`/`localStorage`, or locale formatting during render that differs server vs client → hydration mismatch. Blocking if it breaks the render.
- Server Actions: treat as a backend surface — validate inputs and check authz (hand to `security-review-checklist`).

## Lists & rendering

- **Keys**: stable, unique, tied to data identity. Index-as-key on a reorderable/filterable list is a should-fix (or blocking if it causes state to attach to the wrong row).
- **Virtualization**: long/unbounded lists in RN must use `FlatList`/`FlashList`, not `.map` in a `ScrollView`. Web long lists should virtualize. Rendering thousands of nodes eagerly is a should-fix with evidence.
- **Referential stability**: new object/array/function literals passed as props to memoized children defeat memoization — should-fix when it drives measurable re-renders.
- **RN specifics**: inline `style={{…}}` in hot render paths, unmemoized `renderItem`, missing `getItemLayout` on fixed-height lists, images without dimensions.

## State management

- **Scope creep**: is new state landing in a global store (Redux/Zustand/Context) that could be local component state or server cache? Global state for one screen's UI toggle is a should-fix.
- Server data cached in client state instead of the data layer (React Query/RTK Query/SWR/Next cache) — causes staleness and duplication.
- Context value that is a fresh object every render re-renders all consumers — memoize it.

## Accessibility (regressions are real findings)

- Interactive elements are real controls (`button`/`a`, or RN `accessibilityRole`) — not tap handlers on a `View`/`div`.
- Labels present: `aria-label`/`accessibilityLabel` on icon-only controls; form inputs have associated labels.
- Focus management: modals trap and restore focus; route changes move focus sensibly; visible focus ring not removed.
- Contrast and touch targets (defer detailed pass to `ux-review-heuristics`, but flag obvious regressions — ≥44px targets).

## Bundle & dependencies

- A new dependency for something small/inlinable is a should-fix — name the added weight and ask if it is justified.
- Prefer deep/tree-shakeable imports over whole-library imports (e.g. no `import _ from 'lodash'`).
- Heavy client-only libs should be dynamically imported (`next/dynamic`, lazy) when below the fold.

## Shopify specifics

- Liquid: escape user/metafield output; no unescaped interpolation into markup or `<script>` (XSS — hand to security).
- Hydrogen/Oxygen: loaders run on the server — keep secrets there; don't leak the Storefront/Admin token to the client.
- App Bridge / extensions: verify the session token flow; webhooks verified server-side (security skill).
- Theme/metafield changes: guard for missing metafields; don't assume presence.

## Tests

- Tests assert **behavior** (what the user sees/does), not implementation details.
- **Snapshot-only** tests for logic-bearing components are a should-fix — they pin markup, not correctness. Ask for interaction/assertion tests.
- New conditional branches, edge cases, and error/empty states have coverage matched to risk.
- Async UI uses `findBy`/`waitFor`, not arbitrary timeouts.

## Styling consistency

- Uses the design system's tokens/components, not one-off magic numbers and hex codes.
- No dead styles, duplicated style blocks, or copy-pasted component variants that should be one parameterized component (nit unless it spreads).

## Quick anti-patterns to flag

- `useEffect` fetching without cleanup/abort and without a data layer.
- Index keys on dynamic lists · inline handlers/objects to memoized lists · `.map` in a scroll container.
- `"use client"` at the page root · secrets in client components · hydration-unsafe render.
- Global state for local UI · Context value rebuilt every render.
- Snapshot-only tests · removed accessibility roles/labels · new heavy dep for a one-liner.
