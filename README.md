# Multica Agent Factory

A complete, importable library of **agents and skills** for running software projects end-to-end on [Multica](https://multica.ai) with human + agent teams — product definition, architecture (with a mandatory human approval gate), development, code review, QA, and 360° oversight/reporting.

Built for a stack of: **React, Next.js, React Native (Expo), Shopify, NestJS, Node.js/Express, MongoDB, PostgreSQL**.

## What's inside

| Folder | Contents |
|---|---|
| `docs/` | The operating model: how work flows, board conventions, and the human approval gate every agent obeys. Read these first. |
| `agents/` | 43 agent definitions. Each file is copy-paste-ready: a Multica config table, a fenced **System Instructions** block, the skills to attach, and escalation rules. |
| `skills/` | 47 skills in the [Anthropic Agent Skills open standard](https://agentskills.io) (`<skill>/SKILL.md`) — directly importable into Multica. |

## The roster at a glance

- **Product**: product-manager, business-analyst, technical-writer, seo-specialist
- **Architecture**: system-architect, tech-lead-frontend, tech-lead-backend, tech-lead-mobile
- **Engineering**: react, nextjs, react-native, shopify, nestjs, node-express developers, database-engineer, devops-engineer, release-manager, incident-responder
- **Review**: per-stack PR reviewers (react, nextjs, react-native, shopify, nestjs, node-express, database), ux-design-reviewer, security-reviewer, performance reviewers (web, mobile, backend)
- **QA**: qa-engineer-web, qa-engineer-mobile, qa-engineer-api, bug-triager, test-automation-engineer
- **Data & AI**: analytics-engineer, data-engineer, ai-engineer
- **Oversight**: program-tracker, engineering-auditor, qa-auditor, product-auditor, business-evaluator

Full index with model recommendations and skill attachments: [`docs/04-agent-roster.md`](docs/04-agent-roster.md).

## Importing into Multica

### 1. Import the skills

Pick one:

- **GitHub import (recommended for teams)** — push this repo to GitHub, then in Multica go to **Skills → Import → GitHub**, paste the repo URL, and select the skill folders under `skills/`. Workspace skills sync to every teammate's daemon automatically.
- **Local daemon scan** — copy the skill folders into `~/.agents/skills/` (universal) or `~/.claude/skills/` (Claude Code-specific):
  ```bash
  cp -R skills/*/* ~/.agents/skills/
  ```
  Then in Multica: **Skills → Import → Local** and select them.
- **UI paste** — create a new skill in the Multica UI and paste the `SKILL.md` contents.

### 2. Create the agents

Multica agents are created in the UI (there is no file import for agents):

1. Go to **Settings → Agents → New Agent**.
2. Set the **Name**, **Runtime** (any coding-agent CLI your daemon exposes — Claude Code, Codex, Cursor, Gemini, …), and a **Model** matching the doc's recommended tier.
3. Paste the doc's fenced **System Instructions** block into the System Instructions field.
4. Attach the skills listed in the doc's **Skills to attach** section.
5. Set visibility and concurrency per the config table.

Repeat for every file under `agents/`. Start with the core loop if you want to ramp up gradually: `product-manager`, `system-architect`, one developer, one PR reviewer, one `qa-engineer-*`, `program-tracker`.

### 3. Agree on the board conventions

Multica has a fixed status set and no labels, so there is nothing to create — instead the team adopts the metadata-key conventions in [`docs/03-board-conventions.md`](docs/03-board-conventions.md) and agrees to use them consistently. The load-bearing one is the **`gate=human-approval`** metadata key: the entire human approval gate depends on every teammate treating an issue that carries it as frozen, and on humans being the only ones who remove the key and move the issue onward.

### 4. Read the operating model

[`docs/01-operating-model.md`](docs/01-operating-model.md) describes the full flow: intake → PRD → ADR → **human approval** → build → PR review → QA → ship → report. Share it with the human team; the agents already know it.

## The one rule that is never optional

> **No agent designs and ships architecture on its own.** Any system-design or architectural decision must be written up as an ADR, the issue given the `gate=human-approval` metadata key and moved to `Blocked`, and work stopped until a human approves. Every agent in this library enforces this via the `human-approval-gate` skill.

## License

Internal team library. Review all skill content before importing — Multica does not sign, audit, or sandbox skills.
