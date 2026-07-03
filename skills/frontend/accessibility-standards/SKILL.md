---
name: accessibility-standards
description: WCAG 2.2 AA conventions for web and React Native — semantics, keyboard operability, focus management, contrast, forms, and RN accessibility props. Use when building or reviewing UI, adding interactive components, or checking a change for accessibility compliance.
---

# Accessibility Standards

The bar is **WCAG 2.2 Level AA**. Apply when building or reviewing any UI. Semantics first — reach for ARIA only when native elements can't express the pattern.

## Semantics first

- Use native elements for their behavior: `<button>` for actions, `<a href>` for navigation, `<label>` for inputs, `<nav>`/`<main>`/`<header>`/`<footer>` for landmarks, headings (`<h1>`–`<h6>`) in order.
- A `<div onClick>` is not a button. Native elements come with role, focusability, and keyboard behavior for free; recreating that with ARIA is error-prone.
- Use ARIA only to fill gaps (`aria-expanded`, `aria-controls`, `role="tablist"`), and follow the WAI-ARIA Authoring Practices for composite widgets. **No ARIA is better than bad ARIA.**
- One `<h1>` per page/view; don't skip heading levels for styling.

## Keyboard operability

- Everything interactive must be reachable and operable by keyboard alone (Tab/Shift+Tab, Enter/Space, arrow keys for composite widgets).
- Preserve a logical tab order (DOM order); avoid positive `tabindex`. Use `tabindex="0"` to add custom controls, `-1` to make programmatically focusable.
- Provide a visible **focus indicator** — never `outline: none` without a replacement. WCAG 2.2 adds focus-appearance and focus-not-obscured requirements: don't let sticky headers/toolbars cover the focused element.
- Add a "skip to content" link. Support Escape to close overlays.

## Focus management (SPAs & modals)

- On route change in an SPA, move focus to the new view's heading (or a container with `tabindex=-1`) and update the document title so screen readers announce the change.
- **Modals:** move focus into the dialog on open, **trap focus** within it, restore focus to the trigger on close, mark it `role="dialog"` + `aria-modal="true"` with an accessible name, and make background inert (`inert`/`aria-hidden`).
- Announce dynamic changes with `aria-live` regions (`polite` for status, `assertive` for errors). Don't rely on visual-only updates.

## Color & contrast

- Text contrast **≥ 4.5:1** (normal), **≥ 3:1** (large text ≥ 24px or 18.66px bold). UI components and graphical objects **≥ 3:1**.
- Never convey meaning by color alone — pair with text, icons, or patterns (e.g. error field gets an icon + message, not just red border).
- Respect `prefers-reduced-motion`; provide non-animated alternatives.

## Forms

- Every input has a programmatic label (`<label for>`, or `aria-label`/`aria-labelledby`). Placeholder text is not a label.
- Group related fields with `<fieldset>`/`<legend>`. Mark required fields in text, not color alone.
- Associate errors with `aria-describedby` and announce them (live region or focus the first error). WCAG 2.2: don't require re-entering info already provided; support autofill via correct `autocomplete` attributes.
- Keep error messages specific and adjacent to the field.

## React Native accessibility

- Set `accessibilityRole` (`button`, `header`, `link`, `image`, `adjustable`…) and `accessibilityLabel` on interactive/meaningful elements.
- Reflect state with `accessibilityState` (`{ disabled, selected, checked, expanded }`) and values with `accessibilityValue`.
- Group related content with `accessible` on a wrapper so it reads as one unit; use `accessibilityHint` sparingly for non-obvious outcomes.
- Ensure touch targets are **≥ 44×44pt**; test with VoiceOver (iOS) and TalkBack (Android).

```tsx
<Pressable
  accessibilityRole="button"
  accessibilityLabel="Add to cart"
  accessibilityState={{ disabled: !inStock }}
  onPress={addToCart}
/>
```

## What reviewers check

- Keyboard-only pass: can you reach and operate everything, is focus visible and never trapped/obscured?
- Screen-reader pass: labels, roles, heading order, live-region announcements.
- Contrast values meet AA; meaning never color-only.
- Modals/menus manage focus correctly and restore it.
- Forms: labels, error association, autocomplete.
- Touch targets and reduced-motion (RN/mobile).

## Automated tooling — and its limits

- Run **axe** (`@axe-core/react`, `jest-axe`, Playwright axe) and **eslint-plugin-jsx-a11y** in CI. Add Lighthouse a11y checks.
- Automation catches ~30–40%: missing alt/labels, contrast, invalid ARIA, duplicate ids.
- It **cannot** verify: logical focus order, meaningful alt text, correct reading order, whether keyboard interaction actually works, or that live regions announce sensibly. These require manual keyboard + screen-reader testing — always do both.
