# Human Approval Gates — The Protocol

Multica has no built-in approval feature, so the gate is enforced by **convention encoded in every agent's instructions** (via the `human-approval-gate` skill) plus **board mechanics** built from Multica's native primitives: the `Blocked` status and the **`gate=human-approval` metadata key**. This document is the single source of truth; agent instructions and skills must match it exactly.

## What requires human approval

An **architectural decision** is any choice that is expensive to reverse or that constrains future work, including:

- Introducing/removing a service, database, queue, cache, or third-party dependency with system-wide reach
- Data model / schema design for new domains; breaking schema migrations
- API contracts between services or exposed to clients/partners
- Auth, authorization, or session design; anything touching payments or PII handling
- Choice of framework, hosting, or infrastructure for a new component
- Cross-cutting patterns (event flows, caching strategy, multi-tenancy approach)

**Not** gated (proceed without ADR, but set metadata `no_adr_needed="<one-line justification>"`): bug fixes within existing patterns, copy/UI tweaks, adding endpoints/screens/sections that follow an established, previously-approved pattern, refactors with no contract changes.

**Self-triage is the default**: the agent assigned to the work (developer included) makes this call itself — if the change is clearly in the not-gated list, it sets `no_adr_needed`, comments the justification, and starts immediately. No architecture round-trip and no human confirmation for routine work; the metadata + comment leave the audit trail. Only changes that plausibly touch the gated list (or genuine uncertainty) route to architecture.

When in doubt → it's gated. The cost of one unnecessary approval is minutes; the cost of a bad unreviewed architecture decision is weeks.

## The protocol, step by step

### For the deciding agent (system-architect, tech-lead-*)

1. Write an **ADR** as an issue comment (or linked doc) using the template in `skills/process/adr-writing`. Required sections: **Context, Options Considered (≥2, with trade-offs), Decision, Consequences, Rollback plan**.
2. Set metadata **`needs_adr=true`** (if not already set).
3. Set metadata **`gate=human-approval`**.
4. Move the issue to status **`Blocked`**.
5. Post a short comment tagging the human approvers: what's being decided, the recommended option, and what you need from them.
6. **STOP. Do not proceed. Do not self-approve. Do not change the status or touch the `gate` key again.** If no response after a reasonable period, the program-tracker's report will surface it — that is the escalation path, not proceeding.

### For the human approver (workspace owner/admin) — app-UI only, no metadata editing needed

- **Approve**: reply on the gated issue with a comment starting **`APPROVED`** — `APPROVED: <your name>` is the preferred form, but a bare `APPROVED` counts (your comment authorship is the signature; agents must not bounce an approval over formatting) → move the issue from `Blocked` to `Todo`. That's all.
- **Request changes**: comment `CHANGES REQUESTED: <what>` → move the issue back to `In Progress`.
- **Reject**: comment `REJECTED: <why>` → move to `Backlog` or `Cancelled`.

The **member-authored comment is the approval artifact**. Multica records every comment's author type (`member` vs `agent`) server-side — an agent cannot fake a member comment — so the human never needs to touch metadata (the Multica app's metadata panel is read-only for humans anyway).

**Agent-side bookkeeping (after human approval):** the first agent that picks the issue up verifies a member-authored `APPROVED:` comment exists, then records it in metadata — set `adr_approved=<approver name from the comment>` and remove the `gate` key — citing the approval comment in its own comment. This bookkeeping is the ONLY circumstance in which an agent may remove the `gate` key, and it is valid only when the member-authored approval comment exists.

### For every downstream agent (developers, QA, reviewers)

Before starting work on any issue, check:

1. Does the issue carry metadata **`gate=human-approval`**? If yes, look for a **member-authored** comment starting `APPROVED` (case-insensitive, name optional; check `author_type` — it must be `member`, never `agent`):
   - No such comment → the issue is **frozen** — do not touch it, regardless of status or assignment.
   - Member approval comment present → perform the bookkeeping (set `adr_approved=<name from the comment, or its author>`, remove `gate`, comment citing the approval) and proceed.
2. Does the issue (or its parent/linked design issue) carry **`adr_approved`** or **`no_adr_needed`** metadata, or a member-authored approval comment?
3. If **none of these**: triage it yourself. Clearly routine (not-gated list, nothing on the gated list) → set `no_adr_needed="<one-line justification>"`, comment, and start — do not stop or route. Plausibly gated, or unsure → comment *"Gate check failed: this change may involve an architectural decision and has no approved ADR or `no_adr_needed` triage. Routing to architecture."*, move the issue to `In Progress` with `phase=architecture`, and stop.
4. If your implementation work **uncovers** a decision of the gated kind mid-task (e.g. the approved design doesn't survive contact with the code): stop coding, write up the situation as a new ADR section, set `gate=human-approval`, move the issue to `Blocked`, and wait. Never quietly improvise architecture.

## Gate-violation handling

A **gate violation** is: an agent changing the status of (or removing the `gate` key from) an issue carrying `gate=human-approval` **without a member-authored `APPROVED:` comment on record**, starting development without `adr_approved`/`no_adr_needed`/member approval, or merging architectural change with no ADR on record.

- Any agent that notices a violation sets metadata **`gate_violation=true`** and comments what it saw.
- **program-tracker** lists all `gate_violation` issues in every status report, top section, until a human resolves them.
- **auditors** treat gate violations as their highest-severity finding class.

## Secondary human gates

Beyond architecture, these also stop for a human by convention:

| Gate | Who stops | Human action to proceed |
|---|---|---|
| Production deploy / release | devops-engineer, release-manager | Human triggers or approves the deploy/release |
| Production incident mitigation / rollback | incident-responder | Human approves the mitigation before it is executed |
| Destructive data migration | database-engineer | Human comment `APPROVED` on the migration plan |
| Scope change discovered mid-task | any agent | product-manager + human re-scope the issue |
| Security finding of urgent priority | security-reviewer | Human ack before the PR can merge |
| External communication / publishing | any agent | Human sends/publishes |
