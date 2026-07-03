---
name: analytics-instrumentation
description: Discipline for product analytics — tracking plan as a reviewed doc, event taxonomy, property/identity/consent standards, per-platform implementation (web/RN/server), and validation before Done. Use when adding or reviewing event tracking, defining events, or wiring an analytics SDK.
---

# Analytics Instrumentation

Apply when adding, changing, or reviewing any product analytics event. Bad instrumentation is worse than none: it produces confident wrong numbers. Treat the tracking plan like an API contract.

## Tracking plan first (before any code)

- No event is implemented until it exists in the **tracking plan** — a reviewed doc (spreadsheet or repo file) that is source of truth.
- Each event row specifies: **event name, trigger (exactly when it fires), properties (name + type + enum values), owner, and the question it answers.** If you can't name the decision an event informs, don't add it.
- Changes to the plan are proposed and reviewed like code (PR/comment), not edited silently.

## Event taxonomy

- Names are `object_action` in `snake_case`, past tense on the action: `product_viewed`, `checkout_started`, `order_completed`, `signup_submitted`.
- Be consistent with the object vocabulary (`product`, `cart`, `order`, `account`) — don't mix `product_viewed` and `viewed_item`.
- No free-text where an enum fits: `plan: "pro" | "team" | "enterprise"`, not an open string. Free text fragments dashboards.
- Don't encode values into event names (`clicked_buy_blue_button`) — use a property (`color: "blue"`).

## Property standards

- Attach **required context properties** consistently: platform, app/build version, locale, and (where relevant) surface/screen. Define these once in the wrapper so every event gets them.
- **No PII in properties, ever** — no names, emails, phone numbers, addresses, raw payment data. User identity is only a **hashed or internal user id**, never an email as the id.
- Types are stable: a property is always the same type. Don't send `"true"`/`true`/`1` for the same field across call sites.
- Money as a number in a documented currency + a `currency` property; timestamps as ISO 8601.

## Identity

- Before auth, users have an **anonymous id** (SDK-generated, persisted). Track events against it.
- On login/signup, call **`identify`** with the internal user id to stitch the anonymous history to the known user. Do this once per session at the auth boundary, not on every event.
- Use `alias` only where the platform requires it to merge anon→known ids; follow the vendor's ordering rules. Never re-`identify` with a different id mid-session (it fragments the user).
- On logout, reset the SDK so the next user doesn't inherit the previous identity.

## Consent

- **Check consent state before firing.** If the user hasn't granted analytics consent, buffer or drop events per policy — don't fire and hope.
- Respect regional rules (GDPR/CCPA/ePrivacy): default to no non-essential tracking pre-consent in regulated regions; honor Do-Not-Track/Global Privacy Control where applicable.
- Consent changes take effect immediately (stop firing on withdrawal). Wire consent into the single wrapper so no call site can bypass it.

## Implementation per platform

**One choke-point.** All platforms route through a single typed wrapper module — no call site imports the vendor SDK directly. This is where naming, required props, consent, and PII scrubbing are enforced.

- **Web (Next.js/React):** a typed `track(event, props)` wrapper with a discriminated union / typed event map so unknown events or wrong props fail at compile time. Fire from event handlers, not effects. Page/route views tracked at the router level.
- **React Native (Expo):** same wrapper pattern. Standardize **screen-view** tracking on navigation state change (one place in the navigation container), not ad-hoc per screen.
- **Server (NestJS/Express):** emit events for **source-of-truth actions** — payment captured, subscription renewed, order fulfilled, refund issued — from the server, because the client can be closed/blocked/spoofed. Server events carry the internal user id and a server context.
- Decide client-vs-server per event and **document it** to avoid double counting (see anti-patterns).

## Validation before Done

- Show **evidence**: the event appearing in the vendor's debug/live-view (or a captured network payload) with correct name and properties. "It should fire" is not done.
- Where the platform supports schema validation, wire it into CI (Segment Protocols / Avo / Rudderstack schemas, or a local JSON-schema check against the plan). Violations fail the build.
- Verify identity stitching once end-to-end: anon event → identify → known user shows the earlier event.

## Governance

- The tracking plan is versioned and reviewed like code. Every instrumentation PR references the plan row it implements.
- **Renaming or retyping an event is a breaking change**: it splits historical data. Add a migration note, keep the old event during a transition window if downstream depends on it, and communicate to data consumers.
- Deprecate explicitly (mark in the plan, then remove) — don't leave dead events firing.

## Anti-patterns to flag

- **Track-everything**: instrumenting clicks with no question behind them — noise, cost, and privacy risk.
- **Duplicate events from client and server** for the same action → double-counted metrics. Pick one authority per event.
- **PII in properties** (email, name, phone, full address, card data) → hard finding, remove immediately.
- **Unversioned schema changes / silent renames** → broken funnels, no migration note.
- **SDK called directly from components**, bypassing the wrapper → inconsistent props, no consent gate.
- **Firing in `useEffect`** for user actions → fires on re-render/mount, not on the real interaction.
- **Free-text properties** where an enum belongs → unqueryable data.
