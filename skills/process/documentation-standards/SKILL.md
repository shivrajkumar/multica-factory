---
name: documentation-standards
description: How to write and maintain documentation that ships with the product — doc types and templates, plain-language rules, structure conventions, runnable code samples, versioning, and freshness discipline. Use whenever an agent writes or updates a user guide, API reference, README, runbook, or changelog, or when a shipped feature needs a docs check.
---

# Documentation Standards

Docs are part of the deliverable, not an afterthought. A feature is not `Done` until its docs are checked (Definition of Done). Stale or missing docs are **bugs** — file them, don't ignore them.

Pick the right doc type, use its template, write in plain language, and keep it runnable and current.

## Doc types and templates

### User guide — task-oriented, for someone trying to *do* a thing
```
# <Task the user wants to accomplish>
What you'll achieve (one sentence) and what you need first (prerequisites).
## Steps
1. <imperative step> — with the exact command/click and the expected result.
## Verify it worked
<observable outcome>
## Troubleshooting
<symptom → cause → fix>
```

### API reference — generated from source of truth, not hand-typed
Generate from the OpenAPI/schema so it never drifts from the code. Every operation shows: purpose (one line), auth required, parameters (type, required?, constraints), request example, response example, and error codes with meanings. Hand-write only the narrative intro and end-to-end examples; regenerate the rest each release.

### README — the front door to a repo/package
```
# <Name>  — one-line what it is
## Quick start   (clone → install → run, copy-paste runnable)
## Configuration (env vars: name, purpose, default)
## Common tasks / scripts
## Architecture (one paragraph + link to deeper docs)
## Contributing / where to file issues
```

### Runbook — for an operator during an incident or routine op
```
# Runbook: <system / procedure>
## When to use this
## Preconditions & access needed
## Procedure (numbered, each step verifiable)
## Rollback / abort
## Escalation (who, how) and related dashboards/alerts
```
Runbooks must be executable under stress: no ambiguity, exact commands, decision points spelled out.

### Changelog — see `skills/process/release-management` (user-facing, grouped by type, linked issues).

## Plain-language rules

- **Short sentences.** One idea each. Prefer active voice ("Run X"), not passive.
- **Examples first.** Show a concrete example before the abstract rule; readers pattern-match faster than they parse prose.
- **No unexplained jargon.** Expand an acronym on first use; if a term is unavoidable, define it inline.
- **Task-oriented headings.** "Reset a password", not "Password subsystem". Headings should let a reader scan to their goal.
- **Say what, then why.** Lead with the action; add rationale only when it changes what the reader does.

## Structure conventions

- **One purpose per page.** If a page answers two unrelated questions, split it.
- **Progressive disclosure.** Common path up top; edge cases, options, and internals below or behind links. Don't front-load the reader with everything.
- **Predictable shape.** Same doc type → same section order every time, so readers learn where to look.
- **Link, don't duplicate.** Repeated content drifts; state it once and link.

## Code samples

- **Copy-paste runnable.** No `...`, no invented placeholders the reader can't resolve, no missing imports. If a value must be substituted, mark it clearly (`<YOUR_API_KEY>`) and say where to get it.
- **Tested.** Every sample must have been actually run against the current version. An untested sample is a latent bug.
- **Minimal but complete.** Show the smallest snippet that actually works end-to-end — not a fragment that needs unstated setup.
- **Show the output** the reader should expect, so they can tell success from failure.

## Versioning docs with releases

- Docs version **with** the code. A doc describes a specific version; note which one.
- Breaking changes get a **migration note** (before → after, why, and the exact change to make).
- Keep the previous version's docs reachable while that version is still supported.
- The changelog is the index of what changed and where the new docs live.

## Freshness discipline

- **Every shipped feature gets a docs check.** Part of Definition of Done: new/changed behavior → new/updated docs, verified before the issue closes.
- **Stale docs are bugs.** When you find docs that no longer match reality, file an issue with `type=docs` and the specific mismatch — don't silently work around it.
- Prefer generation and single-sourcing (OpenAPI, typed config) so whole classes of drift can't happen.
- Do a periodic sweep of high-traffic pages (README, quick start, top runbooks) for rot.

## Review path

Docs go through review like code. The **stack reviewer verifies technical accuracy** — that commands run, samples are correct, and API descriptions match the contract. A docs change touching behavior is reviewed alongside the code change, not after it merges.

## Anti-patterns

- Hand-maintaining an API reference that duplicates the schema (it will drift).
- Samples with `...` or placeholders that were never run.
- Wall-of-text pages that mix reference, tutorial, and troubleshooting.
- Shipping a feature and leaving docs "for later" — later is a bug report.
- Jargon and passive voice that make the reader work to extract the action.
