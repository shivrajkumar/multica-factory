# Board Conventions — Statuses, Metadata, Priority, Issue Templates

Multica has a **fixed status set** and **no labels**. The factory therefore uses Multica's native primitives: its 7 statuses, per-issue **metadata** (key/value pairs, set via `multica issue metadata set` or the UI), and **priority**. Agent instructions reference these names **verbatim** — changing a key name means updating every agent.

## Statuses (Multica-native, fixed)

`Backlog` · `Todo` · `In Progress` · `In Review` · `Done` · `Blocked` · `Cancelled`

Because the pipeline has more stages than Multica has statuses, the precise stage lives in the **`phase` metadata key**; the status carries the coarse state:

| Pipeline stage | Status | Metadata |
|---|---|---|
| Filed, not yet worked | `Backlog` | — |
| PRD / stories / acceptance criteria being written | `In Progress` | `phase=product-definition` |
| Design decision being worked; ADR in progress | `In Progress` | `phase=architecture` |
| **THE GATE** — ADR (or other gated plan) awaits a human decision | `Blocked` | `gate=human-approval` |
| Approved and unblocked; a developer may pick it up | `Todo` | `adr_approved` or `no_adr_needed` present |
| Being implemented | `In Progress` | `phase=development` |
| PR open; reviewers engaged | `In Review` | `phase=code-review` |
| Under test against acceptance criteria | `In Review` | `phase=qa` |
| Acceptance criteria verified | `Done` | — |
| Cannot proceed (non-gate blockage) | `Blocked` | `blocked_reason=<what is needed and from whom>` |

**The gate invariant:** an issue with metadata **`gate=human-approval`** is frozen for agents **unless a member-authored comment starting `APPROVED` exists on it** (case-insensitive; `APPROVED: <name>` preferred but a bare `APPROVED` counts — the comment author is the signature). Humans approve entirely from the app UI — an `APPROVED` comment + moving the issue to `Todo`; they never edit metadata (the app's metadata panel is read-only). The first agent that then picks the issue up does the bookkeeping: verifies the comment's `author_type` is `member`, sets `adr_approved=<name from the comment, or its author if no name given>`, and removes the `gate` key — the only case where an agent may touch the `gate` key. Without that member comment, no agent changes a gated issue's status, removes the key, or works on it. A gate-block is distinguished from an ordinary blockage by the presence of the `gate` key — ordinary `Blocked` issues carry `blocked_reason` instead and any teammate may unblock them.

**Update discipline:** when you change status across a phase boundary, set the `phase` key in the same action and say why in a comment.

## Metadata keys (the label replacement)

### Gate & process
| Key | Value | Meaning |
|---|---|---|
| `gate` | `human-approval` | The hard gate is active — frozen for agents |
| `needs_adr` | `true` | An architectural decision is involved; ADR required |
| `adr_approved` | `<approver name>` | A human approved the ADR via a member `APPROVED` comment — recorded as bookkeeping by the first agent to pick the issue up |
| `no_adr_needed` | `"<one-line justification>"` | Triaging agent (the assigned agent by default; architecture for routed work) judged no architectural decision involved |
| `gate_violation` | `true` | Gate protocol was breached — surfaces in every program-tracker report |
| `promote_to_skill` | `true` | This solution should be captured as a reusable skill |
| `blocked_reason` | `"<what/who>"` | Why an ordinary Blocked issue is stuck |
| `phase` | `product-definition` / `architecture` / `development` / `code-review` / `qa` | Precise pipeline stage |

### Work type (`type` key)
`feature` · `bug` · `tech-debt` · `spike` · `hotfix` · `performance` · `incident` · `docs` · `audit-finding`

### Stack routing (`stack` key — drives assignment)
`frontend-react` · `frontend-nextjs` · `mobile-react-native` · `shopify` · `backend-nestjs` · `backend-express` · `database-mongodb` · `database-postgres` · `devops`

Set metadata via CLI: `multica issue metadata set <id> --key stack --value frontend-nextjs`

## Priority (replaces severity)

Multica has no severity field; bugs and audit findings use **priority**:

| Old severity | Multica priority | Examples |
|---|---|---|
| critical | **urgent** | data loss, security breach, blocked critical flow, crash on common path |
| major | **high** | feature broken with a workaround |
| minor | **low** | cosmetic, edge case |

`medium` is the default for ordinary planned work.

## Issue templates

### Feature (filed by humans or business-analyst)
```
## Problem
## Desired outcome
## Constraints / context
Metadata to set: type=feature, stack=<routing>
```

### PRD (added by product-manager as a comment during phase=product-definition)
```
## Problem & goals
## Non-goals
## User stories (each with acceptance criteria: Given/When/Then)
## Success metrics
## Open questions
```

### ADR (added by architect/tech-lead as a comment; template detail in skills/process/adr-writing)
```
## ADR: <title>
### Context
### Options considered   (≥2, with trade-offs)
### Decision (recommended)
### Consequences
### Rollback plan
```

### Bug (filed by QA, reviewers, auditors — metadata type=bug, priority per the table above)
```
## Summary
## Steps to reproduce
## Expected / Actual
## Environment & evidence (logs, screenshots)
Priority: urgent | high | low
```

### Audit finding (filed by oversight agents — metadata type=audit-finding)
```
## What was sampled
## Finding
## Evidence
## Impact & recommendation
Priority: urgent | high | low
```

## Definition of Ready (for `Todo`)
- PRD comment exists with acceptance criteria
- `adr_approved` or `no_adr_needed` metadata present — or the issue is clearly routine, in which case the assigned agent self-triages at pickup (sets `no_adr_needed` with a justification comment) per the gate protocol
- `stack` metadata set
- No unresolved blocked dependency

## Definition of Done (for `Done`)
- All acceptance criteria verified by QA (evidence in comments)
- PR merged with required reviewer approvals (stack reviewer + UX/security/performance/SEO where applicable)
- Automated tests added/updated and passing
- No open urgent/high bugs linked
- Issue comments tell the story: PRD → ADR/approval → PR → QA evidence
