---
name: shopify-theme-release-workflow
description: The team's Shopify theme branch-and-release process — feature branches off PROD, local-first verification on `shopify theme dev`, explicit agent handoffs (dev → review → QA), conditional QA-theme push named <INITIALS>[<feature>], product sign-off, live-code merge + regression retest, human-gated theme publish, and PROD branch merge. Use when developing, QAing, reviewing, or releasing any Shopify theme change.
---

# Shopify Theme Release Workflow

This is the team's release pipeline for Shopify theme work. Two principles drive it:

1. **Local-first.** The default place to verify anything is the local dev server (`shopify theme dev`), not a theme pushed to the store. Pushing a QA theme is a deliberate, conditional step — not a reflex.
2. **The pipeline moves itself.** Every stage ends by explicitly enqueueing the next agent (an `@agent` mention in a comment, or reassignment). Humans are pulled in only at the two real gates — product sign-off and theme publish — or when something is blocked. An issue that sits waiting for a human nudge to advance is a workflow bug.

**Repo docs are the source of truth for repo-specific mechanics.** Before working in a Shopify repo, read its `CLAUDE.md` and `docs/` — in this team's storefront repo that means `docs/shopify-automation-context.md` (store URL, branch conventions, live-theme reconciliation, environment toggles, analytics endpoint) and `docs/testing-synthetic-ids.md` (known test IDs). Where this skill and the repo docs disagree on a mechanical detail, the repo docs win.

## Pipeline at a glance

1. **Develop** on a feature branch cut from the PROD (live) branch.
2. **Verify locally** on `shopify theme dev` — the developer proves the change works before handing off.
3. **PR + handoff to review** — open the PR, enqueue the reviewer.
4. **Review + handoff to QA** — review passes, enqueue QA.
5. **QA pass 1** — on the local dev server by default; QA theme pushed to the store only when required.
6. **Product sign-off** — member-authored comment; human-gated.
7. **Merge latest live code**, retest (regression pass).
8. **Publish** — push final theme, human publishes.
9. **Merge the PR to PROD**, clean up.

## 1. Feature branch

- Branch from the PROD (live) branch, one branch per issue, named descriptively for the change (see repo docs for the local convention). The PROD branch mirrors the currently published theme; nothing lands there except step 9.

## 2. Local verification — the default surface

- Run the local dev server: `shopify theme dev --store <store>` → `http://127.0.0.1:9292`. It renders your working tree against the store's real data with hot reload. Restart it if it goes stale (`EADDRINUSE`/401 → kill and relaunch).
- Drive it with Playwright for anything behavioral; screenshot + computed-style assertions for layout; network capture for analytics events.
- **Synthetic IDs:** pages that render user-specific state (result pages etc.) need a synthetic ID in the URL (e.g. `?id=<synthetic-id>`). Look them up in the repo's synthetic-ID doc (`docs/testing-synthetic-ids.md`) before hunting for one — and when you derive a new working ID, add it back to that doc with its cohort/environment notes. Synthetic IDs are environment-specific (DEV vs PROD API) — a mismatch looks like a page error but isn't one.
- **ENV toggle trap:** if a file's `ENV`/config was flipped to the DEV API for testing, it MUST be flipped back before any commit or theme push. A stray `ENV = 'DEV'` in a diff is a blocking finding.

## 3. PR and handoff to review

- Open a PR targeting the PROD branch, linked to the issue (issue key in title/body/branch).
- Move the issue to `In Review`, set `phase=code-review`, and **post a comment @-mentioning the stack PR reviewer** (agent mention — it enqueues them) with a one-paragraph handoff: what changed, how it was verified locally, anything the reviewer should focus on. Without the mention, nothing runs — the mention IS the handoff.

## 4. Review and handoff to QA

- The reviewer reviews per their protocol. When all required approvals are in, the reviewer sets `phase=qa` and **posts a comment @-mentioning the QA agent** with what to test and where (local dev vs QA theme, synthetic IDs if known). Same rule: no mention, no QA run.

## 5. QA pass 1 — local by default, QA theme when required

- **Default:** QA checks out the PR branch and tests on its own `shopify theme dev` server, with Playwright, using synthetic IDs from the repo doc. This covers the large majority of changes.
- **Push a QA theme to the store only when the change actually requires the store**, e.g.: new sections/settings that need admin-side content entry by someone else, app-block/app integrations, checkout-adjacent behavior, cross-device/shareable testing, or product explicitly asks to click through a preview. That's the exception, driven by what's new in the change — not the routine path.
- When a QA theme IS pushed, the naming convention applies — **developer initials + feature name in brackets**: `<INITIALS>[<feature_name>]`, e.g. `SK[feature_female_result_thinning_moneyback]`; first push `--unpublished`, later pushes to the same theme ID; record `theme_name`, `theme_id`, `preview_url` as issue metadata. Mind the store's theme cap — never delete someone else's theme without confirmation.
- QA posts per-criterion evidence, sets `qa_verified=true` when clean, and **hands off**: on pass, comment mentioning the product member for sign-off (person mention — a notification, not an agent run) with the evidence summary and, if a QA theme exists, the preview link; on fail, move the issue to `Todo` and **@-mention the developer** with the failures.

## 6. Product sign-off — human-gated

- Product reviews the QA evidence (screenshots/recordings from local testing usually suffice) or the preview theme when one exists.
- Sign-off is a **member-authored comment** (e.g. `PRODUCT SIGN-OFF: <name>` — but any clear member-authored sign-off comment counts; agents don't bounce a sign-off over formatting). An agent-authored comment never counts.
- After the member comment exists, an agent records `product_signoff=<name>` metadata citing it. No publish or PROD merge without it.

## 7. Merge latest live code + regression retest

- Merge the latest PROD branch into the feature branch. Conflict hotspots: `config/settings_data.json`, `templates/*.json`, locale files — the live side usually wins unless the feature intentionally changed them.
- **Settings-drift check:** merchants edit the live theme in the admin and those edits bypass git. Pull the live theme's current JSON (`shopify theme pull --live --only config/settings_data.json --only 'templates/*.json' --only 'sections/*.json'`) or follow the repo's live-reconciliation procedure before merging.
- Retest after the merge — locally on `theme dev` by default; also re-push to the QA theme if one exists. A conflict-free merge can still break JSON template/settings rendering; the retest is not optional. Set `live_merged=true` + fresh verification evidence. The retest is a QA handoff like step 5 (mention the QA agent).

## 8. Publish — human-only

- Publishing to live is a **human action** (or a release-manager action explicitly approved by a member comment for that specific release). No agent publishes a theme autonomously, ever. Pushing to the theme marked `live` (`--allow-live`) counts as publishing — same rule.
- Preconditions, verifiable on the issue: post-merge `qa_verified`, `product_signoff`, PR green.
- Mechanics: push the final merged branch to a theme (the QA theme, or a fresh release theme), then a human publishes it via admin or `shopify theme publish <THEME_ID>`.

## 9. Close the loop in git

- Immediately after publish, merge the PR into the PROD branch so git matches live.
- Delete the QA theme if one was pushed (theme-cap hygiene), note it on the issue, and move the issue to `Done` only after publish + PROD merge are both real.

## Failure and rollback

- Regression fails in step 7 → back to development on the same branch; product sign-off stays valid only if scope didn't change.
- Problem after publish → the previous live theme is still on the store: a human republishes it (instant rollback), then the fix flows through this pipeline. Never hotfix the live theme in the admin code editor — it desyncs git and gets overwritten by the next release.

## Metadata keys used

`theme_name`, `theme_id`, `preview_url`, `pr_url`, `qa_verified`, `product_signoff`, `live_merged`, `blocked_reason`.
