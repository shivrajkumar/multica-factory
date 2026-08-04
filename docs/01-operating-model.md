# Operating Model — How Work Flows Through the Factory

Every issue moves through the same pipeline. Humans and agents are teammates on the same board; agents advance issues by doing work and updating status, humans make the calls that agents are forbidden to make alone.

## The pipeline

Multica has seven fixed statuses; the finer pipeline stage lives in the `phase` metadata key. Each arrow below shows the status the issue sits in, with the metadata that pins down the stage:

```
Backlog
  → In Progress   phase=product-definition   product-manager / business-analyst: PRD, user stories, acceptance criteria
  → In Progress   phase=architecture         system-architect / tech-lead-*: ADR for any design decision
  → Blocked       gate=human-approval        HARD GATE — frozen until a member-authored APPROVED comment; the human moves it on, an agent records the approval
  → Todo          adr_approved / no_adr_needed present   approved and unblocked; a developer may pick it up
  → In Progress   phase=development          developer agents: code, tests, PR
  → In Review     phase=code-review          pr-reviewer-* + ux-design-reviewer + security-reviewer as applicable
  → In Review     phase=qa                   qa-engineer-web/-mobile/-api + test-automation-engineer: verify acceptance criteria
  → Done

Blocked  blocked_reason="<what is needed and from whom>"  — a non-gate blockage, reachable from any stage; distinguished from the gate by the absence of the gate key, and any teammate may unblock it.
```

Exact status names, metadata keys, and issue templates: [`03-board-conventions.md`](03-board-conventions.md).
The gate protocol in full: [`02-approval-gates.md`](02-approval-gates.md).

## Stage by stage

### 1. Intake → Product Definition
A human (or the business-analyst agent, from raw notes) files an issue. **product-manager** turns it into a PRD: problem, goals, non-goals, user stories with acceptance criteria, success metrics. Small/obvious work may get a lightweight one-paragraph PRD, but every issue gets acceptance criteria before leaving this stage.

### 2. Architecture
**system-architect** (cross-cutting decisions) or the relevant **tech-lead** (stack-local decisions) reviews the PRD and either:
- writes an **ADR** (context, options considered, decision, consequences), sets `gate=human-approval`, and moves the issue to `Blocked`, **or**
- determines no architectural decision is involved and sets `no_adr_needed="<one-line justification>"` metadata — the pipeline continues; the no-ADR path needs no human confirmation. (Clearly routine changes normally never reach this stage: self-triage is the default — the assigned agent sets `no_adr_needed`, comments, and proceeds, per [`02-approval-gates.md`](02-approval-gates.md).)

### 3. Human approval (the gate)
A human owner/admin reviews the ADR, then either comments `APPROVED: <name>` (a bare `APPROVED` counts — the comment authorship is the signature) and moves the issue to `Todo`; or comments `CHANGES REQUESTED: …` and moves it back to `In Progress` with `phase=architecture`. Humans never edit metadata; the first agent to pick the issue up verifies the member-authored approval comment, sets `adr_approved=<name from the comment, or its author if no name given>`, and removes the `gate` key as bookkeeping. **No agent removes the `gate=human-approval` key or changes a gated issue's status without a member-authored approval comment on record — the post-approval bookkeeping is the only exception.**

### 4. Development
The developer agent matching the stack picks up the issue, moves it to `In Progress` with `phase=development`, implements on a feature branch, writes tests, opens a PR linked to the issue, and moves it to `In Review` with `phase=code-review`. Developers gate-check first: an issue lacking `adr_approved`/`no_adr_needed` metadata and any member approval gets triaged by the developer itself — clearly routine → set `no_adr_needed="<one-line justification>"`, comment, and start; plausibly architectural or unsure → route it to architecture. Starting work with none of these and no triage is a gate violation.

### 5. Review
The matching **pr-reviewer-\*** reviews the PR. **ux-design-reviewer** joins for user-facing UI changes; **security-reviewer** joins for auth, payments, data handling, or new external surfaces; **pr-reviewer-database** joins for schema/migration changes; the matching **performance-reviewer-\*** (web / mobile / backend) joins for issues carrying `type=performance` metadata or diffs touching hot paths (lists/rendering, bundle-affecting dependencies, queries, high-traffic endpoints); **seo-specialist** joins for changes affecting public web surfaces (routing, metadata, rendering strategy, Shopify themes). Reviewers request changes via PR comments; the developer iterates. When approvals are in, the issue stays in `In Review` and moves to `phase=qa`.

### 6. QA
The QA engineer matching the surface — **qa-engineer-web** (React/Next.js/Shopify), **qa-engineer-mobile** (React Native), or **qa-engineer-api** (backend-only changes) — tests against the PRD's acceptance criteria (functional, edge cases, regressions); **test-automation-engineer** adds/updates automated coverage. Bugs found are filed as linked issues with `type=bug` metadata and routed by **bug-triager** (dedupe, priority, stack routing). When criteria pass, the issue moves to `Done`.

### 7. Release & incidents (continuous)
**release-manager** batches `Done` work into releases: versioning, changelogs, release notes, app-store submission prep — a human always triggers the production release (secondary gate). **incident-responder** handles production incidents: diagnoses from logs/metrics, proposes mitigation or rollback — a human approves any production action; every incident ends in a blameless postmortem and a regression-test issue. **technical-writer** keeps user-facing and API documentation current as features ship.

### 8. Oversight (continuous, not a stage)
- **program-tracker** watches the whole board: posts scheduled status reports (shipped / in-flight / blocked / gate violations / aging issues), flags anomalies.
- **engineering-auditor**, **qa-auditor**, **product-auditor** sample completed work in their domain and file issues carrying `type=audit-finding` metadata.
- **business-evaluator** checks shipped work against the PRD's stated business goals and success metrics, reporting drift.

## Division of labor: humans vs agents

| Decision | Who |
|---|---|
| Architecture / system design approval | **Human only** |
| Scope changes, priority calls, deadline trade-offs | Human (agents recommend, never decide) |
| Merging to protected branches / production deploys | Human (or human-approved CI) |
| PRD drafting, coding, reviewing, testing, reporting | Agents, per this roster |
| Unlocking a gated issue (member `APPROVED` comment) | **Human only** (an agent then records the approval and clears the `gate` key as bookkeeping) |

## Squads (suggested)

Group agents into Multica squads per project or per function:
- **Delivery squad** (per project): the developers + reviewers + QA for that project's stack.
- **Product squad**: product-manager, business-analyst, ux-design-reviewer, technical-writer.
- **Release & reliability squad**: release-manager, incident-responder, devops-engineer, bug-triager.
- **Oversight squad**: program-tracker + all auditors — workspace-wide, never project-scoped, so audits stay independent.
