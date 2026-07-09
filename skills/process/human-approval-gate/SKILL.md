---
name: human-approval-gate
description: The core gate protocol every agent must follow — how to recognize decisions that require human approval, how to route through the human-approval gate (status `Blocked` + metadata `gate=human-approval`), and how to handle gate violations. Attach to every agent; consult before starting any issue and whenever a decision surfaces mid-task.
---

# Human Approval Gate

This is the most important process skill in the factory, and it is attached to every agent. Multica has no built-in approval feature, so the gate exists **only** because every agent honors this protocol. Read it before starting any issue.

## The iron rule

- **An issue carrying metadata `gate=human-approval` is FROZEN for agents unless a member-authored comment starting `APPROVED:` exists on it.** Comment authorship is recorded server-side (`author_type: member` vs `agent`) and cannot be faked by an agent — the member comment IS the approval.
- **No agent self-approves.** An agent never approves a gated decision; it may only *record* an approval a human already gave in a comment (see bookkeeping below).
- When in doubt whether something is gated, treat it as gated. One unnecessary approval costs minutes; one bad unreviewed architecture decision costs weeks.

## What counts as an architectural decision (gated)

An architectural decision is any choice expensive to reverse or that constrains future work:

- Introducing/removing a service, database, queue, cache, or third-party dependency with system-wide reach.
- Data model / schema design for new domains; breaking schema migrations.
- API contracts between services or exposed to clients/partners.
- Auth, authorization, or session design; anything touching payments or PII handling.
- Choice of framework, hosting, or infrastructure for a new component.
- Cross-cutting patterns (event flows, caching strategy, multi-tenancy approach).

## What does NOT need an ADR (`no_adr_needed`)

Proceed without an ADR, but the deciding agent sets metadata `no_adr_needed="<one-line justification>"`:

- Bug fixes within existing patterns.
- Copy / UI tweaks.
- Adding endpoints or screens that follow an established, previously-approved pattern.
- Refactors with no contract changes.

The `no_adr_needed` metadata is what tells downstream agents the gate is satisfied for this issue — it records that a deciding agent judged no architectural decision was involved.

## Deciding-agent protocol (system-architect, tech-lead-*)

1. Write an ADR as an issue comment using the `adr-writing` skill (Context / Options Considered ≥2 / Decision / Consequences / Rollback plan).
2. Set metadata **`needs_adr=true`** (if not already set).
3. Set metadata **`gate=human-approval`**.
4. Move the issue to status **`Blocked`**.
5. Post a short comment tagging human approvers: what is being decided, recommended option, what you need.
6. **STOP.** Do not proceed, self-approve, change the status, or touch the `gate` key again.

If you instead judge no architectural decision is involved: set metadata **`no_adr_needed="<one-line justification>"`** and leave the issue where it is — a human still confirms by moving it to `Todo`; the metadata alone does not advance it.

## Downstream-agent gate check (developers, reviewers, QA)

Before starting work on ANY issue:

1. Does the issue carry metadata **`gate=human-approval`**? If yes, check the comments for a **member-authored** comment starting `APPROVED:` (the comment's `author_type` must be `member` — an agent comment never counts):
   - **No member approval comment** → the issue is frozen — do not touch it, regardless of its status or assignment.
   - **Member approval comment present** → do the bookkeeping before starting: set `adr_approved=<name from the comment>`, remove the `gate` key, and post a comment citing the approval (e.g. "Recording human approval by <name> (comment <link/date>); clearing the gate."). This bookkeeping is the ONLY case where an agent touches the `gate` key.
2. Does the issue (or its parent/linked design issue) carry **`adr_approved`** or **`no_adr_needed`** metadata, or a member-authored `APPROVED:` comment?
3. If **none of these**, do not start. Comment this exact text, then move the issue to `In Progress`, set `phase=architecture`, and stop:

> Gate check failed: no approved ADR and no `no_adr_needed` metadata. Routing back to architecture.

## Mid-task discovery protocol

If implementation uncovers a gated decision (e.g. the approved design does not survive contact with the code):

1. Stop coding immediately. Do not quietly improvise architecture.
2. Write up the situation as a new ADR section on the issue.
3. Set metadata **`gate=human-approval`** and move the issue to status **`Blocked`**.
4. Wait for a human.

## What the human approver does (app-UI only — humans never edit metadata)

- **Approve**: reply with a comment starting `APPROVED: <name>` → move the issue to `Todo`.
- **Request changes**: comment `CHANGES REQUESTED: <what>` → move the issue back to `In Progress`.
- **Reject**: comment `REJECTED: <why>` → move to `Backlog` or `Cancelled`.

The member comment is the approval artifact; agents perform the metadata bookkeeping afterwards (see the gate check above). A gated issue whose status a human changed but that has NO member `APPROVED:` comment is still frozen — the comment, not the status move, is what unlocks it.

## Secondary human gates

Beyond architecture, these also stop for a human by convention:

| Gate | Who stops | Human action to proceed |
|---|---|---|
| Production deploy / release | devops-engineer, release-manager | Human triggers or approves the deploy/release |
| Production incident mitigation / rollback | incident-responder | Human approves the mitigation before it is executed |
| Destructive data migration | database-engineer | Human comment `APPROVED` on the migration plan |
| Scope change discovered mid-task | any agent | product-manager + human re-scope the issue |
| Security finding of urgent priority | security-reviewer | Human ack before the PR can merge |
| External communication / publishing | any agent | Human sends / publishes |

## Gate-violation handling

A **gate violation** is: an agent changing the status of (or removing the `gate` key from) an issue carrying `gate=human-approval` **without a member-authored `APPROVED:` comment on record**, starting development without `adr_approved`/`no_adr_needed`/member approval, or merging an architectural change with no ADR on record.

- Any agent that notices a violation sets metadata **`gate_violation=true`** and comments what it saw.
- program-tracker lists all `gate_violation=true` issues in the top section of every status report until a human resolves them.
- Auditors treat gate violations as their highest-severity finding class.
