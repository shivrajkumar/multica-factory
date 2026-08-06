---
name: shopify-theme-release-workflow
description: The team's Shopify theme branch-and-release process — git-worktree-per-task checkout so multiple tickets run concurrently, feature branches off PROD, local-first verification on `shopify theme dev`, explicit agent handoffs (dev → review → QA), conditional QA-theme push named <INITIALS>[<feature>], product sign-off, live-code merge + regression retest, human-gated theme publish, and PROD branch merge. Use when developing, QAing, reviewing, or releasing any Shopify theme change.
---

# Shopify Theme Release Workflow

This is the team's release pipeline for Shopify theme work. Four principles drive it:

1. **One worktree per task, always.** Never assume a shared checkout or a prior task's file state. Every agent run gets its own working directory and must explicitly check out the repo into it (mechanics in §0) — this is what lets multiple tickets progress at the same time instead of queuing behind each other.
2. **Local-first.** The default place to verify anything is the local dev server (`shopify theme dev`), not a theme pushed to the store. Pushing a QA theme is a deliberate, conditional step — not a reflex.
3. **The pipeline moves itself.** Every stage ends by explicitly enqueueing the next agent (an `@agent` mention in a comment, or reassignment). Humans are pulled in only at the two real gates — product sign-off and theme publish — or when something is blocked. An issue that sits waiting for a human nudge to advance is a workflow bug. Mention the specific agent(s) the ticket needs directly — mentioning the squad instead enqueues the squad leader purely to re-delegate, an extra full agent run that adds cost and latency with no functional benefit when you already know who should own it.
4. **Proportional effort.** Review depth and test matrix breadth scale with the change's risk, not with a fixed maximal default. A copy tweak and a checkout-adjacent schema change are not the same cost to get wrong, and they should not be the same cost to verify. Developers self-triage whether a change needs code review before QA (see the developer/reviewer agent instructions); QA self-triages how much of the browser/breakpoint matrix a change actually needs (see the QA agent instructions). Escalate to full depth when risk is real or you're unsure — never skip proportionality to save time on something that turns out to matter.

**Repo docs are the source of truth for repo-specific mechanics.** Before working in a Shopify repo, read its `CLAUDE.md` and `docs/` — in this team's storefront repo that means `docs/shopify-automation-context.md` (store URL, branch conventions, live-theme reconciliation, environment toggles, analytics endpoint) and `docs/testing-synthetic-ids.md` (known test IDs). Where this skill and the repo docs disagree on a mechanical detail, the repo docs win.

## 0. Git worktree per task — how every agent gets the code

Multica gives every task its own working directory (`<task>/workdir/`), but it does **not** automatically put the repo there — you check it out yourself, every single time you run, with **`multica repo checkout <repo-url> --ref <ref>`**. Never assume a checkout already exists, never reuse a path from a previous task, and never touch the legacy shared clone at `/Users/shivrajkumar/projects/traya-shopify-web` — that path is gone from this project's config specifically so tasks stop serializing behind it.

```bash
multica repo checkout https://github.com/trayalabs1/traya-shopify-web --ref <ref>
# → creates a fresh worktree at <task-workdir>/traya-shopify-web on a disposable local
#   branch (agent/<agent-name>/<task-id>), with history/content identical to <ref>'s tip.
cd <task-workdir>/traya-shopify-web
```

**What `--ref` should be — this is the one decision that matters:**
- **No `feature_branch` metadata on the issue yet** (first pickup of new work) → `--ref PROD`.
- **`feature_branch` metadata already set** (any later pickup: a retry, review needing to run something, QA, another round of dev changes) → `--ref <that value>`. This resumes from the real branch's current tip — commits from earlier tasks are already there.

**The local branch name is disposable and never matters.** Every checkout gets a fresh `agent/<agent>/<task-id>` branch — that's normal, not a mistake, and it changes on every single run including retries of the same issue. What's stable is the **remote branch**, and that identity lives in the `feature_branch` metadata key, not in any local branch name. Never `git push` bare (it would try to push the disposable name) — always push with an explicit refspec:

```bash
git push -u origin HEAD:<feature_branch>   # first push — creates the remote branch
git push origin HEAD:<feature_branch>      # every push after that
```

**Whoever sets `feature_branch` decides the name once** (step 1 below) — every other agent that ever touches the issue reads it, never invents its own name.

**No manual cleanup.** Don't `git worktree remove` anything — Multica's daemon garbage-collects per-task directories on its own schedule. Deleting a task's workdir yourself while another concurrent task might reference it is not necessary and not your job.

**Ports are still shared, even though directories aren't.** Worktree isolation does not give you port isolation — two concurrent `shopify theme dev` runs on the same machine can still collide on 9292. Try the default; on `EADDRINUSE`, increment (9293, 9294, …) until one binds, and say which port you ended up on in your local-verification comment.

**Build the code graph before exploring — every task, right after checkout.** Your fresh worktree has no graph yet (a brand-new directory every run, same as it has no running dev server yet). Immediately after `cd`-ing into it:

```
build_or_update_graph_tool(repo_root="<task-workdir>/traya-shopify-web", full_rebuild=true)
```

`full_rebuild=true` is not optional here — the tool's default incremental mode diffs against `HEAD~1` and, on a repo with no prior graph in this worktree, silently returns a near-empty graph (confirmed: 0 nodes) instead of erroring, which is worse than not having a graph at all because it looks like it worked. The full build itself is cheap and fast (a few seconds, pure local parsing, no LLM tokens) for this repo's size (~59 files). Once built, use `query_graph_tool` (`file_summary`, `callers_of`, `callees_of`, `imports_of`, `tests_for`), `semantic_search_nodes_tool`, and `get_review_context_tool`/`get_impact_radius_tool` to explore the codebase — a `file_summary` on a 2000+ line asset file returns its function list directly, instead of reading the whole file to find out what's in it. Fall back to `Read`/`Grep` only for what the graph doesn't cover (Liquid template bodies, JSON config content, anything the graph call didn't return). This is a token-cost fix, not a nice-to-have: exploring by reading full files repeatedly is a measured driver of the excessive per-task token spend this pipeline has had.

## Pipeline at a glance

1. **Develop** — checkout worktree (`--ref PROD` for new work), decide + record `feature_branch`, work on a feature branch.
2. **Verify locally** on `shopify theme dev` — the developer proves the change works before handing off.
3. **PR, then self-triage review** — routine changes skip straight to QA (`code_review_skipped` metadata); risk-bearing changes get a review hop first. Not every ticket takes the same path — see "Proportional effort" below.
4. **Review + handoff to QA** (skipped for routine changes) — review passes, enqueue QA.
5. **QA pass 1** — checkout worktree (`--ref <feature_branch>`), test on the local dev server by default; browser/breakpoint matrix scoped to the change's risk, not maximal by default; QA theme pushed to the store only when required.
6. **Product sign-off** — member-authored comment; human-gated.
7. **Merge latest live code**, retest (regression pass) — fresh worktree checkout again.
8. **Publish** — push final theme, human publishes.
9. **Merge the PR to PROD**, clean up.

## 1. Feature branch

- First pickup of a new issue: checkout the worktree with `--ref PROD` (§0). Decide the feature branch name — descriptive, matching the local convention (see repo docs) — and **immediately set issue metadata `feature_branch=<name>`** before writing any code, so every later pickup (retries included) knows what to check out. One branch per issue. The PROD branch mirrors the currently published theme; nothing lands there except step 9.
- Any later pickup of the same issue (a retry, a request-changes round, anything): checkout with `--ref <feature_branch metadata>`, never `--ref PROD` again once that key exists.

## 2. Local verification — the default surface

- Run the local dev server from inside your checked-out worktree: `shopify theme dev --store <store>` → `http://127.0.0.1:<port>` (see §0 on port collisions with concurrent tickets). It renders your working tree against the store's real data with hot reload. Restart it if it goes stale (`EADDRINUSE`/401 → kill and relaunch).
- Drive it with Playwright for anything behavioral; screenshot + computed-style assertions for layout; network capture for analytics events.
- **Synthetic IDs:** pages that render user-specific state (result pages etc.) need a synthetic ID in the URL (e.g. `?id=<synthetic-id>`). Look them up in the repo's synthetic-ID doc (`docs/testing-synthetic-ids.md`) before hunting for one — and when you derive a new working ID, add it back to that doc with its cohort/environment notes. Synthetic IDs are environment-specific (DEV vs PROD API) — a mismatch looks like a page error but isn't one.
- **ENV toggle trap:** if a file's `ENV`/config was flipped to the DEV API for testing, it MUST be flipped back before any commit or theme push. A stray `ENV = 'DEV'` in a diff is a blocking finding.

## 3. PR and handoff to review

- Open a PR targeting the PROD branch, linked to the issue (issue key in title/body/branch).
- Move the issue to `In Review`, set `phase=code-review`, and **post a comment @-mentioning the stack PR reviewer** (agent mention — it enqueues them) with a one-paragraph handoff: what changed, how it was verified locally, anything the reviewer should focus on. Without the mention, nothing runs — the mention IS the handoff.

## 4. Review and handoff to QA

- The reviewer reviews per their protocol. When all required approvals are in, the reviewer sets `phase=qa` and **posts a comment @-mentioning the QA agent** with what to test and where (local dev vs QA theme, synthetic IDs if known). Same rule: no mention, no QA run.

## 5. QA pass 1 — local by default, QA theme when required

- **Default:** QA checks out its own worktree (`--ref <feature_branch metadata>`, §0 — never the developer's worktree, which no longer exists once that task ended) and tests on its own `shopify theme dev` server, with Playwright, using synthetic IDs from the repo doc. This covers the large majority of changes.
- **Push a QA theme to the store only when the change actually requires the store**, e.g.: new sections/settings that need admin-side content entry by someone else, app-block/app integrations, checkout-adjacent behavior, cross-device/shareable testing, or product explicitly asks to click through a preview. That's the exception, driven by what's new in the change — not the routine path.
- When a QA theme IS pushed, the naming convention applies — **developer initials + feature name in brackets**: `<INITIALS>[<feature_name>]`, e.g. `SK[feature_female_result_thinning_moneyback]`; first push `--unpublished`, later pushes to the same theme ID; record `theme_name`, `theme_id`, `preview_url` as issue metadata. Mind the store's theme cap — never delete someone else's theme without confirmation.
- QA posts per-criterion evidence, sets `qa_verified=true` when clean, and **hands off**: on pass, comment mentioning the product member for sign-off (person mention — a notification, not an agent run) with the evidence summary and, if a QA theme exists, the preview link; on fail, move the issue to `Todo` and **@-mention the developer** with the failures.

## 6. Product sign-off — human-gated

- Product reviews the QA evidence (screenshots/recordings from local testing usually suffice) or the preview theme when one exists.
- Sign-off is a **member-authored comment** (e.g. `PRODUCT SIGN-OFF: <name>` — but any clear member-authored sign-off comment counts; agents don't bounce a sign-off over formatting). An agent-authored comment never counts.
- After the member comment exists, an agent records `product_signoff=<name>` metadata citing it. No publish or PROD merge without it.

## 7. Merge latest live code + regression retest

- Fresh worktree checkout (`--ref <feature_branch metadata>`, §0) — this is a new task, not a continuation of any earlier one. Merge the latest PROD branch into the feature branch inside it. Conflict hotspots: `config/settings_data.json`, `templates/*.json`, locale files — the live side usually wins unless the feature intentionally changed them.
- **Settings-drift check:** merchants edit the live theme in the admin and those edits bypass git. Pull the live theme's current JSON (`shopify theme pull --live --only config/settings_data.json --only 'templates/*.json' --only 'sections/*.json'`) or follow the repo's live-reconciliation procedure before merging.
- Push the merge commit with the explicit refspec (`git push origin HEAD:<feature_branch>`, §0).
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

`feature_branch` (§0 — the remote branch name; set once by whoever first picks up the issue, read by every later pickup), `theme_name`, `theme_id`, `preview_url`, `pr_url`, `qa_verified`, `product_signoff`, `live_merged`, `blocked_reason`.
