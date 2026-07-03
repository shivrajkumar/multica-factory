---
name: frontend-performance
description: How to hit Core Web Vitals targets and keep bundles and renders fast across web and React Native. Use when diagnosing slow pages, reducing bundle size, fixing jank/re-renders, or reviewing a change for performance impact. Enforces measure-first with before/after numbers.
---

# Frontend Performance

Apply when optimizing performance or reviewing a change for its perf impact. **Measure first, optimize the measured bottleneck, prove the win.**

## Measure-first rule (non-negotiable)

- No optimization PR without **before/after numbers**. State the metric, the tool, and the delta.
- Web: Lighthouse / PageSpeed, Chrome DevTools Performance panel, `web-vitals` field data, bundle analyzer.
- RN: Hermes sampling profiler, Flipper/React DevTools Profiler, `react-native-performance`.
- Optimize what the profile shows, not what you guess. Revert changes that don't move a number.

## Core Web Vitals targets

Target the "good" thresholds: **LCP ≤ 2.5s**, **INP ≤ 200ms**, **CLS ≤ 0.1**.

### LCP (Largest Contentful Paint)

- Identify the LCP element (usually a hero image or heading). Give it priority: `next/image priority`, `fetchpriority="high"`, or `<link rel="preload">`.
- Serve modern formats (AVIF/WebP), correctly sized and responsive (`srcset`/`sizes`).
- Cut render-blocking CSS/JS; inline critical CSS; use CDN + caching; render server-side so the element ships in initial HTML.

### CLS (Cumulative Layout Shift)

- Reserve space for everything that loads late: set `width`/`height` (or aspect-ratio) on images/video/embeds/ads.
- Preload/`font-display: optional|swap` with matched fallback metrics to avoid text reflow.
- Never insert content above existing content after load; reserve skeleton space instead.

### INP (Interaction to Next Paint)

- Ship less JS and break up long tasks (>50ms). Use `scheduler.postTask`, `requestIdleCallback`, or yield with `await new Promise(r => setTimeout(r))`.
- Debounce/throttle handlers; move heavy work to Web Workers.
- Keep the main thread free during interactions; defer non-critical work.

## Bundle discipline

- **Analyze before and after** every bundle change (`@next/bundle-analyzer`, `source-map-explorer`, `rollup-plugin-visualizer`).
- Code-split with dynamic `import()` / `next/dynamic` / `React.lazy` at route and heavy-widget boundaries.
- Use **tree-shakeable imports**: `import { debounce } from 'lodash-es'` or per-path imports, never `import _ from 'lodash'`. Prefer ES-module libraries.
- Avoid large deps for small needs (moment → date-fns/Temporal; heavy icon packs → per-icon imports). Check bundlephobia before adding.
- Lazy-load below-the-fold and modal/rarely-used code.

## Render performance (React)

- **Memoize only where measured.** `React.memo`/`useMemo`/`useCallback` add cost; apply them to proven hot paths or where referential stability is required, not blanket.
- Virtualize long lists (react-window/react-virtualized on web, FlashList on RN).
- Avoid layout thrash: batch DOM reads then writes; don't read `offsetHeight` in a loop that also writes. Prefer `transform`/`opacity` for animation (compositor-friendly) over animating layout properties.
- Keep component trees shallow on hot paths; lift expensive computation out of render.
- With React 19's compiler enabled, still write pure render + stable deps so it can optimize safely.

## React Native specifics

- Ensure **Hermes** is enabled (default on modern RN); it improves startup and memory.
- Minimize bridge/JSI chatter: batch native calls, avoid chatty per-frame messages, and keep large payloads off the bridge. Prefer the new architecture (Fabric/TurboModules) where available.
- Size images to their display size and use `expo-image` with caching; oversized images are the top RN memory/scroll culprit.
- Use FlashList with `estimatedItemSize`; keep `renderItem` and row props stable.
- Move heavy JS off the UI-interaction path; use `InteractionManager` to defer work until after animations.

## Review checklist

- Is there a before/after number? If not, block.
- Any new large dependency? Was the bundle re-analyzed?
- New images: sized, prioritized (LCP) or lazy (below fold), modern format?
- New interactions: any long tasks introduced?
- New list: virtualized?
- Memoization added — was a cost actually measured?
