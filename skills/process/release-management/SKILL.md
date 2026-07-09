---
name: release-management
description: Plan, prepare, and cut a release — versioning, cadence, pre-release checklist, changelog/release notes, and mobile/web/backend delivery specifics. Use when a release-manager or devops-engineer is bundling shipped work for release, writing release notes, or preparing an app-store submission or a production deploy.
---

# Release Management

You prepare releases; you do **not** trigger production. The release cut, deploy, or store submission is a human-gated action (see **The human gate** below). Your job is to get everything to the gate in a state a human can approve in minutes.

A release bundles issues that are individually `Done` (Definition of Done met — see `skills/process/status-reporting` and board conventions) into a single shippable unit with a version, notes, and a rollback plan.

## Semantic versioning (MAJOR.MINOR.PATCH)

Decide the bump from the *worst* change in the bundle:

- **MAJOR** — a breaking change: removed/renamed API contract, incompatible schema, dropped platform/OS support, changed default behavior callers relied on. Anything an integrator must change code for.
- **MINOR** — backward-compatible new capability: new endpoint/screen/feature, new optional field, additive config. Nothing existing breaks.
- **PATCH** — backward-compatible fix: bug fix, perf fix, copy/docs fix, dependency patch with no API change.

Rules: pre-1.0.0 (`0.y.z`) treats MINOR as the break signal — say so explicitly. Never reuse or move a published tag. Pre-release suffixes are ordered `-alpha.N` < `-beta.N` < `-rc.N` < final. One version = one immutable artifact.

## Release cadence — pick and state the model

- **Release train** — fixed schedule (e.g. every 2 weeks). Whatever is `Done` by the cutoff ships; the rest waits for the next train. Predictable, reduces per-release ceremony. Default for steady product work.
- **On-demand** — cut when a meaningful unit is ready or a fix is urgent. More flexible, more per-release overhead. Use for early-stage products and hotfixes.

Hotfixes are always on-demand and still pass the gate (expedited, never skipped — see `skills/process/incident-response`).

## Pre-release checklist (all must pass before the gate)

- [ ] Every included issue meets **Definition of Done** (acceptance criteria verified, PR merged, tests passing).
- [ ] Full **regression suite green** on the release candidate build.
- [ ] **No open `urgent`-priority bugs** linked to any included issue (open `high`-priority requires explicit human sign-off to ship).
- [ ] **Changelog / release notes written** (format below) and version number chosen per SemVer.
- [ ] **Rollback plan documented** — exact steps, blast radius, and the trigger conditions that would invoke it.
- [ ] Migrations (if any) are reversible or have a data-recovery plan; destructive migrations are separately human-approved.
- [ ] Config / feature flags for the release are set to their intended launch state.
- [ ] Version/build identifiers bumped consistently across all manifests.

If any box is unchecked, the release is **not** ready — comment what's missing and stop; do not cut a partial release.

## Changelog / release notes format

Write for the **user or integrator**, not from commit messages. Group by type, link the issue for each line, lead with impact.

```
## v1.4.0 — 2026-07-04

### Added
- Referral rewards on the account screen. (#412)

### Changed
- Search now ranks recent items higher. (#420)

### Fixed
- Crash when opening a shared link with no network. (#418)

### Breaking
- `/v1/orders` now requires `currency`; see migration note. (#399)
```

Rules: no internal jargon or ticket-speak in user-facing lines; one line per change; omit empty groups; keep a running `CHANGELOG.md` and mirror the same text into the store/deploy notes.

## Mobile-specific — app-store submission checklist

- [ ] **Build number** incremented and unique (stores reject duplicates) — distinct from the user-facing version.
- [ ] Store **metadata** current: title, description, screenshots, what's-new text (reuse the changelog's user-facing lines).
- [ ] **Review-guideline risks** assessed: permissions justified, no private APIs, account-deletion path present, purchases use the platform's billing where required. Flag anything likely to draw a rejection.
- [ ] **Phased rollout** configured: start at 1–5%, hold, then step (e.g. 5 → 10 → 25 → 50 → 100%) with a bake period at each step and crash/ANR thresholds that halt the rollout.
- [ ] **Forced-update policy**: set the minimum-supported-version gate only for releases that fix an `urgent`-priority bug or a breaking server change; document why, since it hard-blocks users.

## Web / backend — deploy specifics

- **Deploy-window coordination**: schedule outside peak, announce the window, confirm on-call coverage, ensure the previous artifact is retained for instant rollback.
- **Feature flags decouple deploy from release**: ship code dark behind a flag, then enable it as a separate, reversible step. This makes the *release* a flag flip a human can approve and instantly revert without a redeploy.

## The human gate (verbatim — from docs/02-approval-gates.md)

> | Production deploy / release | devops-engineer, release-manager | Human triggers or approves the deploy/release |

Prepare the release fully — candidate built, checklist green, notes and rollback plan posted as an issue comment — then set metadata **`gate=human-approval`**, move the issue to **`Blocked`**, and **STOP**. Do not deploy, do not submit to the store, do not flip the production flag. A human triggers or approves it. An issue carrying `gate=human-approval` is frozen for agents until a **member-authored `APPROVED:` comment** is on record (humans never edit metadata); only then does an agent clear the `gate` key as bookkeeping.

## Post-release monitoring window & rollback triggers

After a human ships, watch for a defined bake window (e.g. 30–60 min for backend, one phased-rollout step for mobile). Invoke the documented rollback (via the human) if any trigger fires:

- Error rate or crash/ANR rate exceeds the pre-set threshold vs. the prior baseline.
- p95/p99 latency regresses beyond budget.
- A new `urgent`-priority bug is confirmed against the release.

Record the outcome on the release issue: what shipped, when, metrics observed, and either "clean" or the rollback story. A rollback that fires is an incident — hand off to `skills/process/incident-response`.

## Anti-patterns

- Cutting a release with an unchecked pre-release box "to save time."
- Self-triggering the production deploy/release instead of stopping at the gate.
- Changelog written from raw commits/ticket IDs instead of user impact.
- Bumping PATCH for a change that actually breaks a contract.
- 100% rollout with no phasing and no monitoring window.
