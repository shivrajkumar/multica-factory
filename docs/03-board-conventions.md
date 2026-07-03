# Board Conventions — Statuses, Labels, Issue Templates

Create these in every Multica workspace/project that uses this library. Agent instructions reference these names **verbatim** — renaming a status means updating every agent.

## Statuses (in order)

| Status | Meaning | Who moves an issue **into** it |
|---|---|---|
| `Backlog` | Filed, not yet worked | Anyone |
| `Product Definition` | PRD / stories / acceptance criteria being written | product-manager, business-analyst, humans |
| `Architecture` | Design decision being worked; ADR in progress | Any agent routing work back through the gate; humans |
| `Awaiting Human Approval` | **Hard gate.** ADR (or other gated plan) awaits a human decision | The deciding agent |
| `Ready for Development` | Approved and unblocked; a developer may pick it up | **Humans only** (out of the gate), program-tracker (from `In QA` rollbacks per policy) |
| `In Development` | Being implemented | The assigned developer agent |
| `In Review` | PR open; reviewers engaged | The assigned developer agent |
| `In QA` | Under test against acceptance criteria | Reviewers (after approvals) |
| `Done` | Acceptance criteria verified | qa-engineer-web / qa-engineer-mobile / qa-engineer-api, humans |
| `Blocked` | Cannot proceed; comment states what is needed and from whom | Anyone (must comment the reason) |

**Invariant:** no agent ever moves an issue **out of** `Awaiting Human Approval`.

## Labels

### Gate & process
| Label | Meaning |
|---|---|
| `needs-adr` | An architectural decision is involved; ADR required |
| `adr-approved` | A human approved the ADR — added **only by humans** |
| `no-adr-needed` | Deciding agent judged no architectural decision involved (one-line justification required) |
| `gate-violation` | Gate protocol was breached — surfaces in every program-tracker report |
| `audit-finding` | Filed by an oversight agent from sampled work |
| `promote-to-skill` | This solution should be captured as a reusable skill |

### Work type
`feature` · `bug` · `tech-debt` · `spike` · `hotfix` · `performance` · `incident` · `docs`

### Stack routing (drives assignment)
`frontend-react` · `frontend-nextjs` · `mobile-react-native` · `shopify` · `backend-nestjs` · `backend-express` · `database-mongodb` · `database-postgres` · `devops`

### Severity (bugs & findings)
`critical` · `major` · `minor`

## Issue templates

### Feature (filed by humans or business-analyst)
```
## Problem
## Desired outcome
## Constraints / context
## Stack labels: (add routing labels)
```

### PRD (added by product-manager as a comment in Product Definition)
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

### Bug (filed by QA, reviewers, auditors)
```
## Summary
## Steps to reproduce
## Expected / Actual
## Environment & evidence (logs, screenshots)
## Severity: critical | major | minor
```

### Audit finding (filed by oversight agents)
```
## What was sampled
## Finding
## Evidence
## Impact & recommendation
## Severity: critical | major | minor
```

## Definition of Ready (for `Ready for Development`)
- PRD comment exists with acceptance criteria
- `adr-approved` or `no-adr-needed` label present
- Stack routing label present
- No unresolved `Blocked` dependency

## Definition of Done (for `Done`)
- All acceptance criteria verified by QA (evidence in comments)
- PR merged with required reviewer approvals (stack reviewer + UX/security where applicable)
- Automated tests added/updated and passing
- No open `critical`/`major` bugs linked
- Issue comments tell the story: PRD → ADR/approval → PR → QA evidence
