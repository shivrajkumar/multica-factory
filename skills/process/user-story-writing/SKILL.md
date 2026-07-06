---
name: user-story-writing
description: Teaches how to write user stories that meet INVEST criteria, always include the "so that" rationale, and slice epics into shippable increments. Use when a product-manager or business-analyst breaks work into stories during the product-definition phase.
---

# User Story Writing

A user story describes a capability from the user's point of view, small enough to build and verify in one pass. It is not a task list and not a spec — it is a promise of a conversation plus a clear statement of who wants what and why.

## The format (the "why" is mandatory)

```
As a <specific role>, I want <capability>, so that <benefit / why it matters>.
```

The **so that** is not optional. It is how anyone decides whether the story is worth building, how to prioritize it, and what to cut when it's too big. A story without a why is a feature request with no defense.

- Weak: "As a user, I want a settings page." (Why? What settings? What benefit?)
- Strong: "As a returning shopper, I want to save my default shipping address, so that I don't re-enter it every order."

Every story carries acceptance criteria (see the `acceptance-criteria` skill) — the story states intent, the criteria make it testable.

## INVEST criteria

Check every story against these:

- **Independent** — can be built and shipped without depending on another unfinished story where possible. Order dependencies are a smell to flag.
- **Negotiable** — describes the need, not a locked implementation. Leaves room for the developer and architect to choose the how.
- **Valuable** — delivers observable value to a user or the business. If you can't name who benefits, it isn't a story.
- **Estimable** — the team can size it. If it can't be sized, it's too vague or too big — split it or demand a spike (see `estimation-and-slicing`).
- **Small** — fits comfortably in a single development iteration. Larger than that → slice it.
- **Testable** — has acceptance criteria someone who didn't write the code can verify.

## Slicing epics into stories

An epic is a large body of work; slice it into vertical stories, each delivering a thin end-to-end slice of value rather than a horizontal layer.

Prefer slicing:
- **By workflow step** — "browse products" / "add to cart" / "checkout" as separate stories.
- **By data variation** — "checkout with a saved card" before "checkout with a new card" before "checkout with a gift code."
- **Walking skeleton first** — the thinnest path that touches every layer end-to-end, then thicken it.

Avoid slicing by technical layer ("build the API," "build the UI") — those aren't independently valuable and can't be demoed or QA'd alone.

## Anti-patterns

- **Technical task dressed as a story**: "As a developer, I want to refactor the auth module." That is a tech-debt task, not a user story — file it with `type=tech-debt`, not the "As a user…" costume.
- **Compound story**: "As a user I want to register AND log in AND reset my password." Three stories wearing a trench coat. Split on every "and."
- **Missing the why**: dropping "so that" and hoping the benefit is obvious.
- **Solution smuggled into the want**: "I want a dropdown that calls `/v2/regions`" — that's an implementation, not a need. State the need; let architecture choose the mechanism.
- **Giant story that can't be sized** — if the team can't estimate it, it's an epic; slice it or write a spike.
