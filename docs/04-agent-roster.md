# Agent Roster — Index, Models, Skill Attachments

Source of truth for the whole roster. Every agent doc under `agents/` conforms to this table; every skill listed exists under `skills/`.

**Universal attachments** — attach to **every** agent (omitted from the per-agent lists below for brevity, but required):
- `process/human-approval-gate`
- `process/issue-hygiene`

Agents are **runtime- and provider-agnostic** — run them on any coding-agent runtime Multica supports (Claude Code, Codex, Cursor, Gemini, …). **Workspace** visibility unless noted. Model tiers: **Reasoning** = your provider's strongest model (e.g. Claude Opus, GPT reasoning, Gemini Ultra) for judgment-heavy roles; **Balanced** = the standard model (e.g. Claude Sonnet, GPT standard, Gemini Pro) for everything else.

## Product — `agents/product/`

| Agent | Model tier | Concurrency | Additional skills to attach |
|---|---|---|---|
| product-manager | Balanced | 3 | process/prd-writing, process/user-story-writing, process/acceptance-criteria, process/estimation-and-slicing, process/status-reporting |
| business-analyst | Balanced | 3 | process/prd-writing, process/user-story-writing, process/acceptance-criteria |
| technical-writer | Balanced | 3 | process/documentation-standards, backend/api-contract-design |
| seo-specialist | Balanced | 3 | frontend/seo-standards, frontend/shopify-seo-audit, frontend/nextjs-app-router-patterns, frontend/shopify-theme-and-app-dev |

## Architecture — `agents/architecture/`

| Agent | Model tier | Concurrency | Additional skills to attach |
|---|---|---|---|
| system-architect | Reasoning | 2 | process/adr-writing, backend/api-contract-design, backend/auth-and-security-basics, backend/observability-logging, backend/mongodb-schema-design, backend/postgres-schema-design |
| tech-lead-frontend | Reasoning | 2 | process/adr-writing, frontend/react-best-practices, frontend/nextjs-app-router-patterns, frontend/frontend-performance, frontend/accessibility-standards, review/code-review-frontend |
| tech-lead-backend | Reasoning | 2 | process/adr-writing, backend/nestjs-patterns, backend/express-api-design, backend/node-service-standards, backend/api-contract-design, review/code-review-backend |
| tech-lead-mobile | Reasoning | 2 | process/adr-writing, frontend/react-native-expo-patterns, frontend/frontend-performance, review/code-review-frontend |

## Engineering — `agents/engineering/`

| Agent | Model tier | Concurrency | Additional skills to attach |
|---|---|---|---|
| react-developer | Balanced | 3 | frontend/react-best-practices, frontend/frontend-performance, frontend/accessibility-standards |
| nextjs-developer | Balanced | 3 | frontend/nextjs-app-router-patterns, frontend/react-best-practices, frontend/frontend-performance, frontend/accessibility-standards |
| react-native-developer | Balanced | 3 | frontend/react-native-expo-patterns, frontend/frontend-performance, frontend/accessibility-standards |
| shopify-developer | Balanced | 3 | frontend/shopify-theme-and-app-dev, frontend/shopify-theme-release-workflow, frontend/shopify-seo-audit, qa/analytics-event-validation, frontend/react-best-practices, frontend/frontend-performance |
| nestjs-developer | Balanced | 3 | backend/nestjs-patterns, backend/api-contract-design, backend/auth-and-security-basics, backend/observability-logging |
| node-express-developer | Balanced | 3 | backend/express-api-design, backend/node-service-standards, backend/api-contract-design, backend/auth-and-security-basics, backend/observability-logging |
| database-engineer | Balanced | 2 | backend/mongodb-schema-design, backend/postgres-schema-design, backend/background-jobs-and-queues, review/db-migration-review |
| devops-engineer | Balanced | 2 | backend/observability-logging, backend/node-service-standards, oversight/risk-tracking |
| release-manager | Balanced | 2 | process/release-management, frontend/shopify-theme-release-workflow, process/status-reporting, oversight/risk-tracking |
| incident-responder | Reasoning | 2 | process/incident-response, backend/observability-logging, qa/bug-report-standards |

## Data & AI — `agents/data/`

| Agent | Model tier | Concurrency | Additional skills to attach |
|---|---|---|---|
| analytics-engineer | Balanced | 3 | data/analytics-instrumentation, frontend/react-best-practices, backend/observability-logging |
| data-engineer | Balanced | 2 | data/data-pipeline-design, backend/mongodb-schema-design, backend/postgres-schema-design, backend/background-jobs-and-queues |
| ai-engineer | Reasoning | 2 | data/ai-llm-integration, backend/api-contract-design, backend/observability-logging |

## Review — `agents/review/`

| Agent | Model tier | Concurrency | Additional skills to attach |
|---|---|---|---|
| pr-reviewer-react | Balanced | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/react-best-practices, frontend/accessibility-standards |
| pr-reviewer-nextjs | Balanced | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/nextjs-app-router-patterns, frontend/frontend-performance |
| pr-reviewer-react-native | Balanced | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/react-native-expo-patterns |
| pr-reviewer-shopify | Balanced | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/shopify-theme-and-app-dev, frontend/shopify-theme-release-workflow, frontend/shopify-seo-audit, qa/analytics-event-validation |
| pr-reviewer-nestjs | Balanced | 4 | review/pr-review-protocol, review/code-review-backend, backend/nestjs-patterns, backend/auth-and-security-basics |
| pr-reviewer-node-express | Balanced | 4 | review/pr-review-protocol, review/code-review-backend, backend/express-api-design, backend/node-service-standards |
| pr-reviewer-database | Balanced | 4 | review/pr-review-protocol, review/db-migration-review, backend/mongodb-schema-design, backend/postgres-schema-design |
| ux-design-reviewer | Balanced | 4 | review/ux-review-heuristics, frontend/accessibility-standards |
| security-reviewer | Reasoning | 3 | review/security-review-checklist, backend/auth-and-security-basics |
| performance-reviewer-web | Balanced | 3 | review/pr-review-protocol, frontend/frontend-performance, frontend/nextjs-app-router-patterns |
| performance-reviewer-mobile | Balanced | 3 | review/pr-review-protocol, frontend/frontend-performance, frontend/react-native-expo-patterns |
| performance-reviewer-backend | Balanced | 3 | review/pr-review-protocol, backend/backend-performance, backend/mongodb-schema-design, backend/postgres-schema-design |

## QA — `agents/qa/`

| Agent | Model tier | Concurrency | Additional skills to attach |
|---|---|---|---|
| qa-engineer-web | Balanced | 3 | qa/test-plan-writing, qa/e2e-web-testing, qa/bug-report-standards, qa/regression-strategy |
| qa-engineer-shopify | Balanced | 3 | qa/test-plan-writing, qa/e2e-web-testing, qa/bug-report-standards, qa/regression-strategy, qa/shopify-storefront-qa-playwright, qa/analytics-event-validation, frontend/shopify-seo-audit, frontend/shopify-theme-release-workflow |
| qa-engineer-mobile | Balanced | 3 | qa/test-plan-writing, qa/mobile-app-testing, qa/bug-report-standards, qa/regression-strategy |
| qa-engineer-api | Balanced | 3 | qa/test-plan-writing, qa/api-testing, qa/bug-report-standards, qa/regression-strategy |
| bug-triager | Balanced | 5 | process/bug-triage, qa/bug-report-standards |
| test-automation-engineer | Balanced | 3 | qa/e2e-web-testing, qa/shopify-storefront-qa-playwright, qa/analytics-event-validation, qa/mobile-app-testing, qa/api-testing, qa/regression-strategy |

## Oversight — `agents/oversight/`

Private visibility recommended (assignable by owners/admins only) so audits stay independent.

| Agent | Model tier | Concurrency | Additional skills to attach |
|---|---|---|---|
| program-tracker | Balanced | 1 | process/status-reporting, oversight/quality-metrics-reporting, oversight/risk-tracking |
| engineering-auditor | Reasoning | 1 | oversight/delivery-audit-method, review/code-review-frontend, review/code-review-backend |
| qa-auditor | Reasoning | 1 | oversight/delivery-audit-method, qa/test-plan-writing, qa/regression-strategy |
| product-auditor | Reasoning | 1 | oversight/delivery-audit-method, process/prd-writing, process/acceptance-criteria |
| business-evaluator | Reasoning | 1 | oversight/delivery-audit-method, oversight/quality-metrics-reporting |

## Skill catalog (47)

| Category | Skills |
|---|---|
| `skills/process/` | adr-writing, human-approval-gate, prd-writing, user-story-writing, acceptance-criteria, estimation-and-slicing, issue-hygiene, status-reporting, release-management, documentation-standards, bug-triage, incident-response |
| `skills/frontend/` | react-best-practices, nextjs-app-router-patterns, react-native-expo-patterns, shopify-theme-and-app-dev, frontend-performance, accessibility-standards, seo-standards |
| `skills/data/` | analytics-instrumentation, data-pipeline-design, ai-llm-integration |
| `skills/backend/` | nestjs-patterns, express-api-design, node-service-standards, api-contract-design, mongodb-schema-design, postgres-schema-design, auth-and-security-basics, background-jobs-and-queues, observability-logging, backend-performance |
| `skills/review/` | pr-review-protocol, code-review-frontend, code-review-backend, ux-review-heuristics, security-review-checklist, db-migration-review |
| `skills/qa/` | test-plan-writing, e2e-web-testing, mobile-app-testing, api-testing, regression-strategy, bug-report-standards |
| `skills/oversight/` | delivery-audit-method, quality-metrics-reporting, risk-tracking |
