---
name: shopify-theme-release-workflow
description: The team's Shopify theme branch-and-release process — feature branches, QA theme naming (<INITIALS>[<feature>]), preview-theme QA, product sign-off, live-code merge + regression retest, human-gated theme publish, and PROD branch merge. Use when developing, QAing, reviewing, or releasing any Shopify theme change.
---

# Shopify Theme Release Workflow

This is the team's release pipeline for Shopify theme work. Every theme change moves through it in order — no step is skipped, and the two sign-offs (QA and product) plus the publish itself are human-gated. Deviating from this flow is a process violation, not a shortcut.

## Pipeline at a glance

1. **Develop** on a feature branch cut from the PROD (live) branch, named for the issue/feature.
2. **Push a QA theme** to the store as an unpublished theme named `<DEV_INITIALS>[<feature_name>]`.
3. **QA verifies** the feature on that preview theme (functional + SEO + analytics events).
4. **Product sign-off** — the product team reviews the preview theme and signs off.
5. **Merge latest live code** into the feature branch, re-push to the same QA theme.
6. **Regression retest** on the merged QA theme.
7. **Publish** the theme to live — human action (or human-approved release step).
8. **Merge the PR to the PROD branch** so git matches what is live. Clean up the QA theme.

## 1. Feature branch

- Branch from the PROD (live) branch, one branch per issue: `feature/<short-name>` or the issue key.
- The PROD branch mirrors the currently published theme at all times. Nothing lands there except step 8.

## 2. QA theme naming and push

- Theme name = **developer initials + feature name in square brackets**: `<INITIALS>[<feature_name>]`, e.g. `SK[feature_female_result_thinning_moneyback]`.
- Initials identify who owns the theme; the bracketed name matches the feature branch so anyone can trace theme → branch → issue.
- First push creates the theme; later pushes must target the **same theme**, never a new one:

```bash
# first push — creates the unpublished QA theme
shopify theme push --unpublished --theme "SK[feature_female_result_thinning_moneyback]"

# subsequent pushes — reuse the theme (find its ID once)
shopify theme list                       # note the QA theme's ID
shopify theme push --theme <THEME_ID>
```

- Record on the issue as metadata: `theme_name`, `theme_id`, and `preview_url` (`https://<store>.myshopify.com/?preview_theme_id=<THEME_ID>`), plus `pr_url` once the PR exists.
- **One QA theme per feature.** Do not stack multiple features into one QA theme; do not push your feature into someone else's theme.

## 3. QA verification (first pass)

- QA tests **on the preview theme only** — never on the live theme. See `qa/shopify-storefront-qa-playwright` for how.
- Scope: the acceptance criteria, plus SEO-visible surfaces and analytics events touched by the change (`qa/analytics-event-validation`).
- QA records evidence per criterion in issue comments and sets metadata `qa_verified=true` when the pass is clean.

## 4. Product sign-off — human-gated

- After QA passes, product reviews the preview theme.
- Sign-off is a **member-authored comment** on the issue (e.g. `PRODUCT SIGN-OFF: <name>`). An agent-authored comment never counts, and no agent may set sign-off state without one.
- Only after the member comment exists does an agent record `product_signoff=<name>` metadata, citing the comment.
- No live merge, publish, or PROD merge happens without it.

## 5. Merge latest live code

The live theme keeps moving while a feature is in QA (other releases, merchant edits in the admin). Before release:

- Merge the **latest PROD branch** into the feature branch. Resolve conflicts carefully — the usual hotspots are `config/settings_data.json`, `templates/*.json`, and locale files, where the live side usually wins unless the feature intentionally changed them.
- **Settings-drift check:** merchants edit the live theme's settings/content in the admin, and those edits live in the theme, not in git. Pull the live theme's current JSON before merging so nothing customized in admin is lost:

```bash
shopify theme pull --live --only config/settings_data.json --only 'templates/*.json' --only 'sections/*.json'
```

- Re-push the merged branch to the **same QA theme** (step 2's theme ID).

## 6. Regression retest — mandatory

- The post-merge QA theme is a different artifact from what QA saw in step 3. Retest it: the feature's criteria again, plus a regression pass over what the merge touched.
- A merge with no code conflicts can still break rendering (JSON template/settings interactions) — the retest is not optional. Set `live_merged=true` + a fresh `qa_verified` comment when clean.

## 7. Publish — human-only

- Publishing a theme to live is a **human action** (or a release-manager action explicitly approved by a member comment for that specific release). No agent publishes a theme autonomously, ever.
- Preconditions, all verifiable on the issue: `qa_verified` after the live merge, `product_signoff` present, PR open and green.
- Publish via admin (Themes → Publish) or `shopify theme publish <THEME_ID>` — human-run.

## 8. Close the loop in git

- Immediately after publish, **merge the PR into the PROD branch** so git matches live. Reference the issue key in the PR (`MUL-123`) so Multica links it.
- Delete the QA theme once merged — stale QA themes pile up against the store's theme limit and confuse the next release. Remove `theme_id`/`preview_url` staleness by commenting that the theme was removed.
- Move the issue to `Done` only after publish + PROD merge are both real.

## Failure and rollback

- Regression fails in step 6 → back to development on the same branch/theme; product sign-off stays valid only if scope didn't change.
- Problem discovered after publish → the previous live theme is still on the store: a human republishes it (instant rollback), then a fix lands through this same pipeline. Never hotfix the live theme in the admin code editor — it desyncs git and gets overwritten by the next release.

## Metadata keys used

`theme_name`, `theme_id`, `preview_url`, `pr_url`, `qa_verified`, `product_signoff`, `live_merged`, `blocked_reason`.
