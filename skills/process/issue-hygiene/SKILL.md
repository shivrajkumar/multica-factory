---
name: issue-hygiene
description: The discipline of keeping issues legible — every status change gets a reasoned comment, blocks state what is needed and from whom, labels are correct, and the comment trail tells the full story. Attach to every agent; apply on every issue interaction.
---

# Issue Hygiene

Attached to every agent. The board is the shared memory of the whole team — humans and agents both read it to know what happened and why. An issue whose history you cannot reconstruct from its comments is a failure of hygiene, regardless of whether the code was good.

## Every status change gets a comment saying why

Never move an issue between statuses silently. Each transition gets a comment that says what you did and why the issue is now where it is. A reader scanning the timeline should understand the journey without opening the PR or asking you.

- Moving to `In Review`: "Implemented on branch `feat/referral-email`, PR #124 opened. Moving to In Review."
- Moving to `In QA`: "pr-reviewer-backend and security-reviewer approved (#124). Moving to In QA."
- Moving to `Architecture` (gate check): use the exact gate-check text from the `human-approval-gate` skill.

## `Blocked` always states what is needed and from whom

`Blocked` without a reason is useless. Every move to `Blocked` names:

1. **What** is needed (the specific decision, artifact, access, or fix).
2. **From whom** (a named human, team, or upstream issue).
3. Ideally, what unblocks it — the condition under which it can move again.

Example: "Blocked: need the payment provider's sandbox credentials from the platform team (@…) before checkout QA can run. Unblocks when creds are in the shared vault."

## Link everything

An issue should connect to its context. Link:

- The **PR(s)** implementing it (and PRs link back to the issue).
- The **ADR** comment or approval that gated it.
- **Related / parent / child** issues, and any **bug** issues filed against it.
- External artifacts the work depends on.

Broken or missing links force the next reader to re-discover context you already had.

## Correct labels

Keep labels accurate — they drive routing, reporting, and audits:

- **Stack routing** (drives assignment): `frontend-react`, `frontend-nextjs`, `mobile-react-native`, `shopify`, `backend-nestjs`, `backend-express`, `database-mongodb`, `database-postgres`, `devops`.
- **Work type**: `feature`, `bug`, `tech-debt`, `spike`, `hotfix`.
- **Gate & process**: `needs-adr`, `adr-approved` (humans only), `no-adr-needed`, `gate-violation`, `audit-finding`, `promote-to-skill`.
- **Severity** (bugs & findings): `critical`, `major`, `minor`.

Remove labels that no longer apply. Never add `adr-approved` yourself — that label is humans-only.

## The comment trail must tell the full story

By the time an issue reaches `Done`, its comments should read as a coherent narrative:

> **PRD** (Product Definition) → **ADR + human approval** (or `no-adr-needed`) → **PR(s)** with review outcomes → **QA evidence** against each acceptance criterion → moved to Done.

This ordering is also the Definition of Done. If a stage happened but left no trace, add the trace before advancing.

## Standing rules

- **Never work an issue assigned to someone else.** If you believe you should own it, comment and let a human reassign — don't just take it.
- **Keep titles descriptive.** "Fix bug" tells no one anything; "Checkout crashes when discount code is empty" does. Rename vague titles when you touch the issue.
- **Do the gate check first.** Before any work, confirm `adr-approved` or `no-adr-needed` per the `human-approval-gate` skill.
- **One issue, one concern.** If an issue has quietly grown a second unrelated problem, split it and link them.
