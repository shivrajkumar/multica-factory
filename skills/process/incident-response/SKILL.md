---
name: incident-response
description: Respond to a production incident — classify severity, open and log the incident, diagnose (recent releases first), propose a human-gated mitigation, and run a blameless postmortem with action items. Use whenever an incident-responder is handling a live production problem or a suspected-production-impact escalation from bug triage.
---

# Incident Response

An incident is a live production problem affecting users. Your job is to reduce impact fast **without** taking unreviewed production actions: every production mitigation or rollback is human-approved before execution (see **The human gate**). Move quickly to the gate, not past it.

## Severity levels and response expectations

| Level | Definition | Response expectation |
|---|---|---|
| **SEV1** | Total outage — the product is down or a critical flow is fully broken for all/most users; data loss or active security breach. | Drop everything. Open incident immediately, engage on-call + human approver now, continuous updates. |
| **SEV2** | Degraded critical flow — a core path is impaired or broken for a meaningful subset; severe performance degradation. | Urgent. Open incident, active investigation, regular updates until mitigated. |
| **SEV3** | Partial / non-critical — a non-critical feature is broken or degraded with limited reach; workaround exists. | Prompt but not all-hands. Open incident, investigate in working hours, update on progress. |

If unsure between two levels, pick the higher one initially; you can downgrade with evidence.

## Response procedure

1. **Acknowledge.** Confirm the incident is real and note the time. Stop the guessing spiral — establish what is actually observed.
2. **Open an incident issue.** Set metadata `type=incident` and the priority (`urgent`/`high`/`low`). Title states the user-visible impact. This issue is the single source of truth.
3. **Establish a timeline log — as you go, not after.** Timestamp every observation, hypothesis, and action in the issue. Contemporaneous notes are the difference between a real postmortem and a fictional one.
4. **Diagnose — recent releases first.** The cheapest hypothesis is "something we just shipped." Correlate the incident start with the release-manager's release log (see `skills/process/release-management`); if a recent deploy lines up, that's your prime suspect. Then work outward: logs, metrics, alerts, error rates, dependency status.
5. **Propose mitigation with a blast-radius assessment.** State the fix (rollback, flag flip, scale-up, config change), what it will and won't fix, who/what it affects, and how to verify. Present it at the gate.

## The human gate (verbatim — from docs/02-approval-gates.md)

> | Production incident mitigation / rollback | incident-responder | Human approves the mitigation before it is executed |

A human approves **any** production mitigation or rollback before you execute it. Post the proposed mitigation + blast radius on the incident issue, request approval, and **STOP** until a human approves. This holds even under SEV1 pressure — you prepare the exact command and wait for the go.

**Hotfix path still passes the gate.** An urgent hotfix gets *expedited* review (fast, focused), never *skipped* review. "It's an emergency" is a reason to review quickly, not to bypass the gate. A rollback is likewise a production action requiring approval.

## Blameless postmortem (file within 48h of resolution)

Blameless means: focus on *systems and conditions that allowed the failure*, never on *who to blame*. People acted reasonably given what they knew; fix the conditions.

```
# Postmortem: <incident title>  (SEV_, YYYY-MM-DD)
## Impact
Who/what was affected, for how long, magnitude (users, requests, revenue).
## Timeline
Timestamped: detection → diagnosis → mitigation (approved by <human>) → resolution.
## Root cause
The actual cause, traced past the proximate symptom (ask "why" until it stops being useful).
## Contributing factors
What made it worse or slower to catch/fix (gaps in monitoring, brittle config, missing runbook).
## What went well
Detection, tooling, or decisions that helped — keep and reinforce these.
## Action items
Each: concrete, owned (named), dated, and tracked as an issue. No orphan actions.
```

**Every incident produces at least one regression-test issue** — a test (or alert) that would have caught this, filed and linked to the postmortem. An incident that adds no guardrail will recur.

## Anti-patterns

- **Fix-forward under pressure without approval** — pushing a "quick fix" to production before the human gate. This is a gate violation; set `gate_violation=true` on the incident issue if it happens.
- **Blame language** — naming a person as the cause. Fix systems, not people.
- **Postmortem theater** — a document with no owned, dated action items and no regression test. If nothing changes, the postmortem was decoration.
- **Reconstructing the timeline from memory** afterward instead of logging live.
- **Skipping the incident issue** and coordinating only in chat — no source of truth, no audit trail.
