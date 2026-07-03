# Getting Started with Multica + This Library

This guide takes a team from zero to a running agent factory.

## 1. Set up Multica

1. **Create a workspace** at [multica.ai](https://multica.ai) (cloud) or self-host via Docker Compose / Kubernetes (see the [multica-ai/multica](https://github.com/multica-ai/multica) repo).
2. **Install the daemon** on each machine that will execute agent tasks. Agents never run on Multica's servers — the daemon runs the AI coding CLIs locally:
   ```bash
   multica daemon start
   ```
3. **Verify runtimes**: the daemon auto-detects coding CLIs on your PATH (Claude Code, Codex, Cursor, Gemini, etc.). Check **Settings → Runtimes** — you need at least **Claude Code** available, since every agent in this library targets it.
4. **Invite the humans**: add teammates in **Settings → Members**. Assign owner/admin roles sparingly — approval-gate overrides are owner/admin-only by our convention.

## 2. Import this library

Follow the three import steps in the [README](../README.md): skills first, then agents, then board setup. Order matters — agents reference skills by name when you attach them, and both reference board statuses.

## 3. Connect your repositories

Give the daemon machines access to your project repos (git credentials, `.env` files per project). Each agent's task runs in a working directory the daemon prepares; repo-level skills in `.agents/skills/` inside your project repos are also discovered automatically.

## 4. Run a pilot issue end-to-end

Before letting the factory loose on real work, run one small feature through the full pipeline to verify the wiring:

1. Create an issue: *"Add a health-check endpoint to the API"*.
2. Assign to **product-manager** → expect a PRD comment and status `Product Definition` → `Architecture`.
3. **system-architect** picks it up → expect an ADR comment and status `Awaiting Human Approval`. **The agent must stop here.**
4. A human reviews the ADR, comments `APPROVED`, adds the `adr-approved` label, and moves the issue to `Ready for Development`.
5. Assign to the matching developer agent → code + PR → status `In Review`.
6. Assign the matching **pr-reviewer** → review comments → developer addresses → status `In QA`.
7. The matching QA agent (**qa-engineer-api** for this endpoint example) verifies against acceptance criteria → status `Done`.
8. Check that **program-tracker**'s next report includes the shipped issue.

If any agent skipped the `Awaiting Human Approval` stop, its skills are not attached correctly — fix before proceeding.

## 5. Scale up

- Attach the **oversight agents** (auditors, business-evaluator) once a steady flow of completed work exists for them to sample.
- Set **concurrency limits** conservatively at first (2–3 per agent), raise as trust grows.
- Add project-specific skills over time — every recurring solution should become a skill (`docs/03-board-conventions.md` has the `promote-to-skill` label convention).

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Agent doesn't see a skill | Skill not attached to the agent, or workspace skill not synced — re-check attachment in the agent's settings. |
| Agent starts work on an unapproved issue | `human-approval-gate` skill missing from its attachments, or the issue lacks the `needs-adr` label logic — see `docs/02-approval-gates.md`. |
| Runtime missing in Settings → Runtimes | CLI not on the daemon machine's PATH; restart the daemon after installing. |
| Two skills with the same name conflict | Provider-specific directory wins over `~/.agents/skills/`; remove the duplicate. |
