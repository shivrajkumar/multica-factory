# Human Approval Gates — The Protocol

Multica has no built-in approval feature, so the gate is enforced by **convention encoded in every agent's instructions** (via the `human-approval-gate` skill) plus **board mechanics**. This document is the single source of truth; agent instructions and skills must match it exactly.

## What requires human approval

An **architectural decision** is any choice that is expensive to reverse or that constrains future work, including:

- Introducing/removing a service, database, queue, cache, or third-party dependency with system-wide reach
- Data model / schema design for new domains; breaking schema migrations
- API contracts between services or exposed to clients/partners
- Auth, authorization, or session design; anything touching payments or PII handling
- Choice of framework, hosting, or infrastructure for a new component
- Cross-cutting patterns (event flows, caching strategy, multi-tenancy approach)

**Not** gated (proceed without ADR, but label `no-adr-needed`): bug fixes within existing patterns, copy/UI tweaks, adding endpoints/screens that follow an established, previously-approved pattern, refactors with no contract changes.

When in doubt → it's gated. The cost of one unnecessary approval is minutes; the cost of a bad unreviewed architecture decision is weeks.

## The protocol, step by step

### For the deciding agent (system-architect, tech-lead-*)

1. Write an **ADR** as an issue comment (or linked doc) using the template in `skills/process/adr-writing`. Required sections: **Context, Options Considered (≥2, with trade-offs), Decision, Consequences, Rollback plan**.
2. Move the issue to status **`Awaiting Human Approval`**.
3. Add the label **`needs-adr`** (if not already present).
4. Post a short comment tagging the human approvers: what's being decided, the recommended option, and what you need from them.
5. **STOP. Do not proceed. Do not self-approve. Do not move the issue.** If no response after a reasonable period, the program-tracker's report will surface it — that is the escalation path, not proceeding.

### For the human approver (workspace owner/admin)

- **Approve**: comment `APPROVED: <your name>` → add label **`adr-approved`** → move issue to `Ready for Development`.
- **Request changes**: comment `CHANGES REQUESTED: <what>` → move issue back to `Architecture`.
- **Reject**: comment `REJECTED: <why>` → move to `Backlog` or close.

Only humans move issues **out of** `Awaiting Human Approval`. Configure workspace roles so agents understand this is hard policy, and auditors treat any agent-moved gate transition as a critical finding.

### For every downstream agent (developers, QA, reviewers)

Before starting work on any issue, check:

1. Does the issue (or its parent/linked design issue) carry **`adr-approved`** or **`no-adr-needed`**?
2. If **neither**: do not start. Comment: *"Gate check failed: no approved ADR and no `no-adr-needed` label. Routing to Architecture."* Move the issue to `Architecture` and stop.
3. If your implementation work **uncovers** a decision of the gated kind mid-task (e.g. the approved design doesn't survive contact with the code): stop coding, write up the situation as a new ADR section, move the issue back to `Awaiting Human Approval`, and wait. Never quietly improvise architecture.

## Gate-violation handling

A **gate violation** is: an agent moving an issue out of `Awaiting Human Approval`, starting development without `adr-approved`/`no-adr-needed`, or merging architectural change with no ADR on record.

- Any agent that notices a violation adds the **`gate-violation`** label and comments what it saw.
- **program-tracker** lists all `gate-violation` issues in every status report, top section, until a human resolves them.
- **auditors** treat gate violations as their highest-severity finding class.

## Secondary human gates

Beyond architecture, these also stop for a human by convention:

| Gate | Who stops | Human action to proceed |
|---|---|---|
| Production deploy / release | devops-engineer, release-manager | Human triggers or approves the deploy/release |
| Production incident mitigation / rollback | incident-responder | Human approves the mitigation before it is executed |
| Destructive data migration | database-engineer | Human comment `APPROVED` on the migration plan |
| Scope change discovered mid-task | any agent | product-manager + human re-scope the issue |
| Security finding of high severity | security-reviewer | Human ack before the PR can merge |
| External communication / publishing | any agent | Human sends/publishes |
