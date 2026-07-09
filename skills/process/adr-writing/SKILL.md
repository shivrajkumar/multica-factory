---
name: adr-writing
description: Teaches how to write an Architecture Decision Record (ADR) for a gated design decision and route it correctly to the human approval gate. Use whenever a system-architect or tech-lead must document an architectural choice before development can start.
---

# ADR Writing

You write ADRs when an issue involves an **architectural decision** — a choice that is expensive to reverse or constrains future work. If you are unsure whether a decision is gated, load the `human-approval-gate` skill first. When in doubt, it is gated.

An ADR is a durable record of *why* a decision was made, written so a teammate six months from now (or a human approver today) can judge it without re-deriving your reasoning. It is not a design doc and not a sales pitch.

## The template

Post the ADR as an issue comment using exactly these sections:

```
## ADR: <short imperative title, e.g. "Use Postgres for the billing domain">

### Context
What forced this decision now. The problem, the constraints (latency, team skills,
existing stack, deadlines), and what is already true that limits the options.

### Options Considered   (≥2, each with honest trade-offs)
**Option A — <name>**
- Pros: …
- Cons: …
- Reversibility: easy / moderate / hard, and why.

**Option B — <name>**
- Pros: …
- Cons: …
- Reversibility: …

(Add Option C… as needed. Every option must be one a competent engineer would
actually consider — no strawmen.)

### Decision (recommended)
Which option you recommend and the single most important reason. Name the trade-off
you are consciously accepting.

### Consequences
What becomes easier, what becomes harder, what new obligations this creates
(ops burden, migrations, monitoring, follow-up issues to file).

### Rollback plan
If this turns out wrong, how do we back out? What is the blast radius and the cost?
If rollback is effectively impossible, say so plainly — that raises the stakes of approval.
```

## Good vs bad ADRs

A **good** ADR:
- Presents real alternatives with genuine trade-offs, including the option you rejected but that a smart person might prefer.
- Assesses reversibility honestly — cheap-to-reverse decisions need less agonizing; one-way doors need more.
- Has a **boring-technology bias**: prefer proven, well-understood tools already in the stack over novel ones, and justify any new dependency against that bias.
- Is specific enough to disagree with. "We'll use a queue" is not a decision; "We'll use the existing Redis instance as the queue via BullMQ, accepting at-least-once delivery" is.

A **bad** ADR:
- Lists one real option and one obviously-bad foil to make the choice look forced.
- Hides the downside of the recommended option or omits the rollback plan.
- Reaches for a new framework/service when an existing one would do, without justifying the added surface area.
- Is so vague it commits to nothing and cannot be reviewed.

## Worked mini-example

> ### Context
> The new referral feature needs to send emails. We have no email infrastructure. ~500 emails/day expected, transactional only, must not block the request path.
>
> ### Options Considered
> **A — Managed provider (Postmark)**: Pros: reliable delivery, deliverability handled, minutes to integrate. Cons: new third-party dependency, per-email cost, PII (email addresses) leaves our systems. Reversibility: moderate — swap the client behind our own interface.
> **B — Self-hosted SMTP (Postfix)**: Pros: no per-email cost, data stays in-house. Cons: deliverability/IP-reputation is a full-time job, ops burden, easy to get blacklisted. Reversibility: hard — infra to tear down.
>
> ### Decision (recommended)
> Option A. At our volume, deliverability-as-a-service is worth the dependency; running our own MTA is a known trap. Accepting the per-email cost and the PII-processor relationship (to be covered by DPA).
>
> ### Consequences
> New vendor to monitor; need to abstract send behind an `EmailSender` interface so B stays possible; file a follow-up issue for the DPA review.
>
> ### Rollback plan
> All sends go through `EmailSender`; swapping providers is a config + adapter change, ~1 day. No data migration needed.

## Final step (do this every time — do not skip)

1. Post the completed ADR as a comment on the issue.
2. Set metadata **`needs_adr=true`**.
3. Set metadata **`gate=human-approval`**.
4. Move the issue to status **`Blocked`**.
5. Post a short follow-up comment tagging the human approvers: what is being decided, your recommended option, and what you need from them.
6. **STOP.** Do not proceed, do not self-approve, do not change the status or touch the `gate` key again. An issue carrying `gate=human-approval` is frozen for agents until a **member-authored `APPROVED:` comment** is on record; a human approves by commenting `APPROVED: <name>` and moving the issue to `Todo` (humans never edit metadata). The first agent to pick it up then does the bookkeeping — set `adr_approved`, remove the `gate` key — per the `human-approval-gate` skill. If there is no response, the program-tracker report is the escalation path — not proceeding.
