---
name: shopify-theme-release-workflow
description: The team's Shopify theme branch-and-release process — git-worktree-per-task checkout so multiple tickets run concurrently, feature branches off PROD, local-first verification on `shopify theme dev`, explicit agent handoffs (dev → review → QA), conditional QA-theme push named <INITIALS>[<feature>], product sign-off, live-code merge + regression retest, human-gated theme publish, and PROD branch merge. Use when developing, QAing, reviewing, or releasing any Shopify theme change.
---

# Shopify Theme Release Workflow

Four principles: **(1) one worktree per task** — every run gets its own directory and checks the repo out itself (§0), so tickets run concurrently instead of queuing. **(2) Local-first** — `shopify theme dev` is the default verification surface; pushing a QA theme is a deliberate exception, not a reflex. **(3) The pipeline moves itself** — every stage ends by @-mentioning the *specific* next agent (never the squad — that just enqueues the leader to re-delegate, a wasted extra hop); an issue waiting on a human nudge is a bug. **(4) Proportional effort** — review depth and test-matrix breadth scale with the change's risk, not a fixed maximal default; escalate when risk is real or you're unsure, never to save time on something that turns out to matter.

**Repo docs win on mechanics.** Read `CLAUDE.md` and `docs/` (`shopify-automation-context.md`, `testing-synthetic-ids.md`) before working — where they disagree with this skill on a mechanical detail, they're authoritative.

## 0. Git worktree per task — how every agent gets the code

Multica gives every task its own directory but does **not** put the repo there automatically — check it out yourself, every run: `multica repo checkout <repo-url> --ref <ref>` → creates a worktree at `<task-workdir>/traya-shopify-web` on a disposable local branch (`agent/<agent>/<task-id>` — ignore its name, it's different every run). Never assume a checkout exists, never reuse a path from a prior task, never touch the legacy shared clone at `/Users/shivrajkumar/projects/traya-shopify-web`.

**`--ref`**: no `feature_branch` metadata yet → `PROD` (first pickup — then decide the branch name and set that metadata immediately, before any code, so every later pickup knows what to resume). `feature_branch` already set → that value, always, never `PROD` again.

**Push with an explicit refspec**, never a bare `git push` (it would push the disposable local name): `git push -u origin HEAD:<feature_branch>` (first push), `git push origin HEAD:<feature_branch>` (after).

No manual worktree cleanup — Multica's daemon garbage-collects task directories. Ports are still shared even though directories aren't: `shopify theme dev` defaults to 9292; on `EADDRINUSE` increment (9293, …) and note which port you used.

**Build the code graph right after checkout, before exploring:**
```
build_or_update_graph_tool(repo_root="<task-workdir>/traya-shopify-web", full_rebuild=true)
```
`full_rebuild=true` is required — the default incremental mode diffs against `HEAD~1` and on a fresh worktree silently returns a near-empty graph instead of erroring. The build itself is seconds, pure local parsing, no LLM tokens. Then prefer `query_graph_tool` (`file_summary`, `callers_of`, `callees_of`, `imports_of`, `tests_for`), `semantic_search_nodes_tool`, and `get_review_context_tool`/`get_impact_radius_tool` over reading full files — a `file_summary` on a 2000-line file returns its function list directly. Fall back to `Read`/`Grep` only for what the graph doesn't cover (Liquid bodies, JSON content).

## Pipeline at a glance

1. Develop — checkout (§0, `--ref PROD` for new work), record `feature_branch`, implement.
2. Verify locally on `shopify theme dev`.
3. PR, then self-triage review — routine skips straight to QA (`code_review_skipped` metadata); risk-bearing gets a review hop.
4. Review + handoff to QA (skipped for routine changes).
5. QA pass 1 — checkout (§0, `--ref <feature_branch>`), local dev server by default, matrix scoped to risk.
6. Product sign-off — member-authored comment, human-gated.
7. Merge latest live code, retest — fresh checkout again.
8. Publish — human-only.
9. Merge PR to PROD, done.

## 1. Feature branch

First pickup: checkout `--ref PROD` (§0), pick a descriptive name matching repo convention, **set `feature_branch` metadata before writing any code**. One branch per issue; PROD mirrors the live theme, nothing lands there except step 9. Any later pickup (retry, request-changes round, anything): checkout `--ref <feature_branch>`, never `PROD` again.

## 2. Local verification

`shopify theme dev --store <store>` from your worktree renders it against real store data with hot reload; restart on staleness. Drive with Playwright for behavior, screenshots + computed-style for layout, network capture for analytics. **Synthetic IDs** (stateful pages need `?id=<synthetic-id>`): look them up in `docs/testing-synthetic-ids.md` first, add newly-derived ones back with cohort/environment notes — they're environment-specific (DEV vs PROD API), a mismatch looks like a page error but isn't. **ENV toggle trap**: any file flipped to the DEV API for testing must be flipped back before commit/push — a stray `ENV = 'DEV'` is a blocking finding.

## 3. PR and handoff to review

Open a PR targeting PROD, linked to the issue. Move to `In Review`, set `phase=code-review`, and @-mention the stack PR reviewer with what changed, how it was verified, what to focus on — the mention IS the handoff, nothing runs without it.

## 4. Review and handoff to QA

Reviewer reviews per protocol. All required approvals in → set `phase=qa`, @-mention the QA agent with what to test and where (local dev vs QA theme, synthetic IDs). No mention, no QA run.

## 5. QA pass 1 — local by default, QA theme when required

Default: QA's own checkout (§0, `--ref <feature_branch>` — never the developer's worktree, which no longer exists), own `shopify theme dev`, Playwright, synthetic IDs from the doc — covers most changes. Push a QA theme only when the change genuinely needs the store (new admin-entered settings/content, app blocks, checkout-adjacent behavior, cross-device preview) — the exception, not the default. Naming: `<INITIALS>[<feature_name>]`, e.g. `SK[feature_female_result_thinning_moneyback]`; first push `--unpublished`, later pushes to the same theme ID; record `theme_name`/`theme_id`/`preview_url` metadata. Mind the store's 100-theme cap.

QA posts per-criterion evidence, sets `qa_verified=true` when clean, and hands off: pass → comment mentioning the product member for sign-off (a notification, not an agent run) with the evidence and preview link if any; fail → `Todo` + @-mention the developer with the failures.

## 6. Product sign-off — human-gated

Product reviews the QA evidence or preview theme. Sign-off is a member-authored comment (`PRODUCT SIGN-OFF: <name>` preferred, but any clear one counts — don't bounce over formatting); an agent comment never counts. Once it exists, an agent records `product_signoff=<name>` citing it. No publish or PROD merge without it.

## 7. Merge latest live code + regression retest

Fresh checkout (§0, `--ref <feature_branch>` — a new task, not a continuation). Merge PROD into the feature branch; conflict hotspots are `config/settings_data.json`, `templates/*.json`, locale files — the live side usually wins unless the feature intentionally changed them. **Settings-drift check**: merchants edit the live theme in admin, bypassing git — pull its current JSON (`shopify theme pull --live --only config/settings_data.json --only 'templates/*.json' --only 'sections/*.json'`) or follow the repo's reconciliation procedure before merging. Push with the explicit refspec (§0). Retest — local by default, re-push to the QA theme if one exists; a conflict-free merge can still break JSON template/settings rendering, so the retest isn't optional. Set `live_merged=true` + fresh evidence; this is a QA handoff like step 5.

## 8. Publish — human-only

A human action (or release-manager, explicitly approved by a member comment for that release) — no agent publishes autonomously, ever; pushing to the `live` theme (`--allow-live`) counts as publishing. Preconditions: post-merge `qa_verified`, `product_signoff`, PR green. Push the final branch to a theme, then a human publishes via admin or `shopify theme publish <THEME_ID>`.

## 9. Close the loop in git

Merge the PR into PROD immediately after publish so git matches live. Delete the QA theme if one was pushed, note it, and move to `Done` only once publish + PROD merge are both real.

## Failure and rollback

Regression fails in step 7 → back to development on the same branch; sign-off stays valid only if scope didn't change. Problem after publish → a human republishes the previous live theme (instant rollback), then the fix flows through this pipeline again. Never hotfix the live theme in the admin code editor — it desyncs git and gets overwritten by the next release.

## Metadata keys

`feature_branch`, `theme_name`, `theme_id`, `preview_url`, `pr_url`, `code_review_skipped`, `qa_verified`, `product_signoff`, `live_merged`, `blocked_reason`.
