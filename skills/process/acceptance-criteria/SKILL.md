---
name: acceptance-criteria
description: Teaches how to write acceptance criteria in Given/When/Then form that are testable by someone who didn't write the code, covering happy path plus edge and error cases. Use when writing or reviewing the criteria attached to any user story before it can leave the product-definition phase.
---

# Acceptance Criteria

Acceptance criteria define "done" for a story in terms anyone can verify. QA will test against these **verbatim** — so write them as observable behavior, not implementation, and write enough of them that passing them means the feature actually works.

## The format: Given / When / Then

```
Given <the starting context / preconditions>
When  <the action the user or system takes>
Then  <the observable, checkable outcome>
```

- **Given** sets up state a tester can put the system into.
- **When** is a single, concrete action.
- **Then** is something a tester can *see* — a screen, a value, a message, a stored record, a status code. Never "the system works correctly."

Example:

```
Given a shopper with an empty cart,
When they add an in-stock item,
Then the cart badge shows "1" and the item appears in the cart with its price.
```

## Every story needs happy path + at least one edge/error case

A story covered only by its happy path is under-specified — the failures are where bugs live. For every story write, at minimum:

1. The **happy path** — the main success scenario.
2. At least one **edge or error case** — empty input, boundary value, unauthorized user, network/service failure, duplicate action, expired token, etc.

Example set for "apply a discount code":

```
Happy path:
Given a valid, active code "SAVE10",
When the shopper applies it at checkout,
Then the order total drops by 10% and a confirmation line shows the discount.

Edge / error:
Given an expired code,
When the shopper applies it,
Then no discount is applied and the message "This code has expired" is shown.

Given a code already used on this order,
When the shopper applies it again,
Then the total does not change and "Code already applied" is shown.
```

## Testable by someone who didn't write the code

The person verifying may be a QA agent or a human who has never seen the implementation. That means:

- **Observable, not internal.** "Then the `discountApplied` flag is true" is not testable from the outside. "Then the total shows ₹90" is.
- **Specific values, not vagueness.** "Then it responds quickly" → "Then the response returns in < 500ms." "Then an error shows" → name the message.
- **Self-contained.** The Given must be reachable without secret setup knowledge; if special state is needed, state how to reach it.
- **One outcome per criterion.** If a Then has an "and" that hides a second independent check, split it so a partial failure is unambiguous.

## Write so evidence is possible

QA verifies these and attaches evidence (per the Definition of Done). Write each criterion so evidence — a screenshot, a log line, an API response, a DB row — can *exist* for it. If you cannot imagine what evidence would prove a criterion passed, rewrite it until you can.

## Checklist before you finish

- [ ] Every story has at least one happy-path criterion.
- [ ] Every story has at least one edge/error criterion.
- [ ] Every Then is observable from outside the code.
- [ ] Every value/message is specific, not "correct" / "appropriate" / "fast."
- [ ] Each criterion checks exactly one thing.
- [ ] A tester with no code access could execute each one and produce evidence.
