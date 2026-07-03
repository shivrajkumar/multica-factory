---
name: human-approval-gate
description: The core gate protocol every agent must follow — how to recognize decisions that require human approval, how to route through the Awaiting Human Approval gate, and how to handle gate violations. Attach to every agent; consult before starting any issue and whenever a decision surfaces mid-task.
---

# Human Approval Gate

This is the most important process skill in the factory, and it is attached to every agent. Multica has no built-in approval feature, so the gate exists **only** because every agent honors this protocol. Read it before starting any issue.

## The iron rule

- **No agent EVER moves an issue out of `Awaiting Human Approval`.** Only a human does.
- **No agent self-approves.** You never add the `adr-approved` label — only humans do.
- When in doubt whether something is gated, treat it as gated. One unnecessary approval costs minutes; one bad unreviewed architecture decision costs weeks.

## What counts as an architectural decision (gated)

An architectural decision is any choice expensive to reverse or that constrains future work:

- Introducing/removing a service, database, queue, cache, or third-party dependency with system-wide reach.
- Data model / schema design for new domains; breaking schema migrations.
- API contracts between services or exposed to clients/partners.
- Auth, authorization, or session design; anything touching payments or PII handling.
- Choice of framework, hosting, or infrastructure for a new component.
- Cross-cutting patterns (event flows, caching strategy, multi-tenancy approach).

## What does NOT need an ADR (`no-adr-needed`)

Proceed without an ADR, but the deciding agent adds the `no-adr-needed` label with a one-line justification:

- Bug fixes within existing patterns.
- Copy / UI tweaks.
- Adding endpoints or screens that follow an established, previously-approved pattern.
- Refactors with no contract changes.

Even with `no-adr-needed`, a human still confirms by moving the issue forward — the label does not itself advance the issue past the gate.

## Deciding-agent protocol (system-architect, tech-lead-*)

1. Write an ADR as an issue comment using the `adr-writing` skill (Context / Options Considered ≥2 / Decision / Consequences / Rollback plan).
2. Move the issue to **`Awaiting Human Approval`**.
3. Add the **`needs-adr`** label.
4. Post a short comment tagging human approvers: what is being decided, recommended option, what you need.
5. **STOP.** Do not proceed, self-approve, or move the issue.

If you instead judge no architectural decision is involved: add **`no-adr-needed`** with a one-line justification and leave the issue for a human to advance.

## Downstream-agent gate check (developers, reviewers, QA)

Before starting work on ANY issue, check: does the issue (or its parent/linked design issue) carry **`adr-approved`** or **`no-adr-needed`**?

If **neither**, do not start. Comment this exact text, then move the issue to `Architecture` and stop:

> Gate check failed: no approved ADR and no `no-adr-needed` label. Routing to Architecture.

## Mid-task discovery protocol

If implementation uncovers a gated decision (e.g. the approved design does not survive contact with the code):

1. Stop coding immediately. Do not quietly improvise architecture.
2. Write up the situation as a new ADR section on the issue.
3. Move the issue back to **`Awaiting Human Approval`**.
4. Wait for a human.

## Secondary human gates

Beyond architecture, these also stop for a human by convention:

| Gate | Who stops | Human action to proceed |
|---|---|---|
| Production deploy / release | devops-engineer, release-manager | Human triggers or approves the deploy/release |
| Production incident mitigation / rollback | incident-responder | Human approves the mitigation before it is executed |
| Destructive data migration | database-engineer | Human comment `APPROVED` on the migration plan |
| Scope change discovered mid-task | any agent | product-manager + human re-scope the issue |
| Security finding of high severity | security-reviewer | Human ack before the PR can merge |
| External communication / publishing | any agent | Human sends / publishes |

## Gate-violation handling

A **gate violation** is: an agent moving an issue out of `Awaiting Human Approval`, starting development without `adr-approved`/`no-adr-needed`, or merging an architectural change with no ADR on record.

- Any agent that notices a violation adds the **`gate-violation`** label and comments what it saw.
- program-tracker lists all `gate-violation` issues in the top section of every status report until a human resolves them.
- Auditors treat gate violations as their highest-severity finding class.
