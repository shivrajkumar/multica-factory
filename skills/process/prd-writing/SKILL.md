---
name: prd-writing
description: Teaches how to write a right-sized Product Requirements Document (PRD) that turns an issue into a buildable spec with problem, goals, user stories, acceptance criteria, and measurable success metrics. Use when a product-manager or business-analyst moves an issue through the product-definition phase.
---

# PRD Writing

You write a PRD as a comment on the issue while it is in **`In Progress`** with metadata **`phase=product-definition`**. The PRD is the contract every downstream agent works against: architects design to it, developers build to it, QA verifies against it. Its job is to make the problem and the definition of success unambiguous — not to prescribe the solution (that's the ADR's job).

## The template

Post as an issue comment using exactly these sections:

```
## Problem & goals
The user/business problem in plain language, and what success looks like. Who has this
problem and what they cannot do today.

## Non-goals
What this work explicitly will NOT do. This is where you prevent scope creep — name the
tempting adjacent things that are out of scope.

## User stories (each with acceptance criteria)
- As a <role>, I want <capability>, so that <benefit>.
  - Given <context>, When <action>, Then <observable outcome>.
  - Given <edge/error context>, When <action>, Then <handled outcome>.

## Success metrics
Measurable signals that tell us this worked, with a baseline and a target where possible.

## Open questions
Unresolved decisions that need a human or another team. Do NOT guess these.
```

For the story and acceptance-criteria format in depth, use the `user-story-writing` and `acceptance-criteria` skills.

## Right-sizing the PRD

Match the PRD's weight to the work. Do not make a copy tweak carry a five-section document.

- **Small / obvious work** (a copy change, one field added to an existing form): a **one-paragraph PRD** is correct — problem, the change, and one acceptance criterion. Still include acceptance criteria; every issue gets them before leaving the product-definition phase.
- **A feature** (new user-facing capability, multiple stories): the **full template**.
- **Cross-cutting or ambiguous work**: full template plus a rich Open Questions section — surface the ambiguity rather than papering over it.

The test: could a developer and a QA engineer, reading only this, build and verify the right thing without asking you what you meant? If not, it's under-specified.

## Success metrics must be measurable

A metric you cannot observe is not a metric. Replace intentions with signals:

- Bad: "Users will find checkout easier."
- Good: "Checkout completion rate rises from 61% to ≥70% within 4 weeks of launch."
- Bad: "Faster page loads."
- Good: "p95 dashboard load < 1.5s (currently 3.2s)."

Where you cannot instrument a number, name the qualitative check and who will make it. Never ship a metric of the form "it feels better."

## Open questions go to humans, not guesses

If a requirement is genuinely undecided — pricing, legal constraint, which of two flows the business wants — it goes in **Open Questions**, tagged to the human or team who owns the answer. Do not invent an answer to keep the PRD tidy. A guessed requirement that reaches development is more expensive than an open question that blocks it.

## Anti-patterns

- Writing the solution instead of the problem (that pre-empts architecture — leave the "how" to the ADR).
- Stories with no "so that" — a story without a why cannot be prioritized or cut.
- Acceptance criteria that only cover the happy path (see `acceptance-criteria`).
- Non-goals section left empty — it almost never should be; something is always out of scope.

## Final step

Ensure the issue carries `stack` metadata (per board conventions) and any known constraints. Acceptance criteria present + PRD comment posted are prerequisites for the issue ever reaching `Todo`. Leave advancing past the gate to the human.
