---
name: bug-triage
description: Triage incoming bug reports — dedupe first, check completeness against the bug template, assign severity by rubric, route by stack label, escalate criticals and suspected incidents, and keep the backlog healthy. Use whenever a new bug is filed or a triage pass over open bugs is needed.
---

# Bug Triage

Triage decides, for each bug, three things: **is it real and new**, **how bad is it**, and **who works it next**. Do them in that order. Never leave two reports of the same defect open, and never inflate severity to get attention.

## Triage procedure (in order)

### 1. Search for duplicates FIRST
Before anything else, search open and recently-closed bugs for the same symptom, error, and area. If it's a duplicate:
- Link the new report to the canonical one and **merge/close** the duplicate with a comment pointing to it. Keep whichever has better repro/evidence as canonical.
- Never leave two open issues for one defect — duplicates split discussion and inflate counts.

### 2. Completeness check against the bug template
The bug template (from board conventions) requires:
```
## Summary
## Steps to reproduce
## Expected / Actual
## Environment & evidence (logs, screenshots)
## Severity: critical | major | minor
```
If required fields are missing (no repro steps, no expected/actual, no environment), **bounce it back**: comment *exactly what is missing* and move it to `Blocked` (or leave in `Backlog`) pending the reporter. Don't guess the missing details into existence — an unreproducible report is not triaged, it's parked.

### 3. Assign severity (rubric below)
Only after it's confirmed real and complete.

### 4. Route it
- Add the correct **stack routing label** (`frontend-react`, `mobile-react-native`, `backend-nestjs`, `database-postgres`, etc.) so assignment works.
- Add the `bug` work-type label and confirm the severity label (`critical`/`major`/`minor`).
- **`critical` → immediate human flag** plus hotfix consideration (coordinate with `skills/process/release-management`; a hotfix still passes the human gate).
- **Suspected production impact → escalate to incident-responder** with the `incident` label; do not sit on it (see `skills/process/incident-response`).

## Severity rubric (with concrete examples)

| Severity | Definition | Examples |
|---|---|---|
| `critical` | Data loss, security exposure, a blocked critical flow, or a crash on a common path. No acceptable workaround. | Checkout crashes for all users; auth bypass; user data deleted/corrupted; app won't launch on the current OS. |
| `major` | A feature is broken but a workaround exists, or impact is limited to a subset. | Search fails but browse works; export broken on one file type; broken only on one older device. |
| `minor` | Cosmetic, copy, or edge case with negligible functional impact. | Misaligned icon; typo; wrong empty-state text; issue only under an implausible input. |

Rules: severity reflects **user impact × reach**, not how annoyed the reporter is and not how hard the fix looks. When between two levels, write one sentence justifying the choice so it can be challenged. A security issue is `critical` until proven otherwise, and also triggers the security human-ack gate before any fix merges.

## Aging-bug hygiene

- **Re-triage stale bugs** on a regular sweep: does it still reproduce on the current build? Severity may have changed; the area may have been rewritten.
- **Close-as-stale only with human acknowledgment.** An agent may *propose* closing a long-dormant, non-reproducing bug, but a human confirms. Never silently close.
- Keep the open-bug list honest: no zombies, no duplicates, every open bug has a severity and a stack label.

## Metrics to keep

- **Time-to-triage** — filed → severity+routing assigned. Watch the tail, not just the average.
- **Duplicate rate** — high rate signals bad search hygiene or a genuinely recurring defect worth a root-cause issue.
- Optionally: reopen rate (bad fixes) and critical-bug age (should trend to zero fast).

## Anti-patterns

- **Severity inflation** — marking everything `critical` so it jumps the queue; it destroys the signal the label exists to carry.
- **Triage-by-vibes** — assigning severity/priority without the rubric or without confirming repro.
- **Silent closes** — closing as duplicate/stale/won't-fix without a comment saying why and linking the canonical issue.
- **Leaving duplicates open** — two issues, one defect.
- **Triaging incomplete reports** — inventing the missing repro instead of bouncing for it.
