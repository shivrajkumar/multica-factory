# Operating Model — How Work Flows Through the Factory

Every issue moves through the same pipeline. Humans and agents are teammates on the same board; agents advance issues by doing work and updating status, humans make the calls that agents are forbidden to make alone.

## The pipeline

```
Backlog
  → Product Definition        (product-manager / business-analyst: PRD, user stories, acceptance criteria)
  → Architecture              (system-architect / tech-lead-*: ADR for any design decision)
  → Awaiting Human Approval   (HARD GATE — only a human moves an issue out of this status)
  → Ready for Development
  → In Development            (developer agents: code, tests, PR)
  → In Review                 (pr-reviewer-* + ux-design-reviewer + security-reviewer as applicable)
  → In QA                     (qa-engineer-web/-mobile/-api + test-automation-engineer: verify acceptance criteria)
  → Done

Blocked — reachable from any stage; requires a comment stating what is needed and from whom.
```

Exact status names, labels, and issue templates: [`03-board-conventions.md`](03-board-conventions.md).
The gate protocol in full: [`02-approval-gates.md`](02-approval-gates.md).

## Stage by stage

### 1. Intake → Product Definition
A human (or the business-analyst agent, from raw notes) files an issue. **product-manager** turns it into a PRD: problem, goals, non-goals, user stories with acceptance criteria, success metrics. Small/obvious work may get a lightweight one-paragraph PRD, but every issue gets acceptance criteria before leaving this stage.

### 2. Architecture
**system-architect** (cross-cutting decisions) or the relevant **tech-lead** (stack-local decisions) reviews the PRD and either:
- writes an **ADR** (context, options considered, decision, consequences) and moves the issue to `Awaiting Human Approval`, **or**
- determines no architectural decision is involved and adds the `no-adr-needed` label with a one-line justification — a human must still confirm by moving the issue forward.

### 3. Human approval (the gate)
A human owner/admin reviews the ADR, then either comments `APPROVED` + adds `adr-approved` + moves to `Ready for Development`, or comments `CHANGES REQUESTED: …` and moves back to `Architecture`. **No agent ever moves an issue out of `Awaiting Human Approval`.**

### 4. Development
The developer agent matching the stack picks up the issue, implements on a feature branch, writes tests, opens a PR linked to the issue, and moves it to `In Review`. Developers refuse issues that lack `adr-approved`/`no-adr-needed` — that's a gate violation.

### 5. Review
The matching **pr-reviewer-\*** reviews the PR. **ux-design-reviewer** joins for user-facing UI changes; **security-reviewer** joins for auth, payments, data handling, or new external surfaces; **pr-reviewer-database** joins for schema/migration changes; the matching **performance-reviewer-\*** (web / mobile / backend) joins for issues labeled `performance` or diffs touching hot paths (lists/rendering, bundle-affecting dependencies, queries, high-traffic endpoints); **seo-specialist** joins for changes affecting public web surfaces (routing, metadata, rendering strategy, Shopify themes). Reviewers request changes via PR comments; the developer iterates. When approvals are in, the issue moves to `In QA`.

### 6. QA
The QA engineer matching the surface — **qa-engineer-web** (React/Next.js/Shopify), **qa-engineer-mobile** (React Native), or **qa-engineer-api** (backend-only changes) — tests against the PRD's acceptance criteria (functional, edge cases, regressions); **test-automation-engineer** adds/updates automated coverage. Bugs found are filed as linked issues with the `bug` label and routed by **bug-triager** (dedupe, severity, stack routing). When criteria pass, the issue moves to `Done`.

### 7. Release & incidents (continuous)
**release-manager** batches `Done` work into releases: versioning, changelogs, release notes, app-store submission prep — a human always triggers the production release (secondary gate). **incident-responder** handles production incidents: diagnoses from logs/metrics, proposes mitigation or rollback — a human approves any production action; every incident ends in a blameless postmortem and a regression-test issue. **technical-writer** keeps user-facing and API documentation current as features ship.

### 8. Oversight (continuous, not a stage)
- **program-tracker** watches the whole board: posts scheduled status reports (shipped / in-flight / blocked / gate violations / aging issues), flags anomalies.
- **engineering-auditor**, **qa-auditor**, **product-auditor** sample completed work in their domain and file `audit-finding` issues.
- **business-evaluator** checks shipped work against the PRD's stated business goals and success metrics, reporting drift.

## Division of labor: humans vs agents

| Decision | Who |
|---|---|
| Architecture / system design approval | **Human only** |
| Scope changes, priority calls, deadline trade-offs | Human (agents recommend, never decide) |
| Merging to protected branches / production deploys | Human (or human-approved CI) |
| PRD drafting, coding, reviewing, testing, reporting | Agents, per this roster |
| Moving issues out of `Awaiting Human Approval` | **Human only** |

## Squads (suggested)

Group agents into Multica squads per project or per function:
- **Delivery squad** (per project): the developers + reviewers + QA for that project's stack.
- **Product squad**: product-manager, business-analyst, ux-design-reviewer, technical-writer.
- **Release & reliability squad**: release-manager, incident-responder, devops-engineer, bug-triager.
- **Oversight squad**: program-tracker + all auditors — workspace-wide, never project-scoped, so audits stay independent.
