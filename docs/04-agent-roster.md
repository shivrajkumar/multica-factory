# Agent Roster — Index, Models, Skill Attachments

Source of truth for the whole roster. Every agent doc under `agents/` conforms to this table; every skill listed exists under `skills/`.

**Universal attachments** — attach to **every** agent (omitted from the per-agent lists below for brevity, but required):
- `process/human-approval-gate`
- `process/issue-hygiene`

All agents run on the **Claude Code** runtime, **Workspace** visibility unless noted. Model recommendations assume Claude models; adjust to your access.

## Product — `agents/product/`

| Agent | Model | Concurrency | Additional skills to attach |
|---|---|---|---|
| product-manager | Sonnet | 3 | process/prd-writing, process/user-story-writing, process/acceptance-criteria, process/estimation-and-slicing, process/status-reporting |
| business-analyst | Sonnet | 3 | process/prd-writing, process/user-story-writing, process/acceptance-criteria |
| technical-writer | Sonnet | 3 | process/documentation-standards, backend/api-contract-design |
| seo-specialist | Sonnet | 3 | frontend/seo-standards, frontend/nextjs-app-router-patterns, frontend/shopify-theme-and-app-dev |

## Architecture — `agents/architecture/`

| Agent | Model | Concurrency | Additional skills to attach |
|---|---|---|---|
| system-architect | Opus | 2 | process/adr-writing, backend/api-contract-design, backend/auth-and-security-basics, backend/observability-logging, backend/mongodb-schema-design, backend/postgres-schema-design |
| tech-lead-frontend | Opus | 2 | process/adr-writing, frontend/react-best-practices, frontend/nextjs-app-router-patterns, frontend/frontend-performance, frontend/accessibility-standards, review/code-review-frontend |
| tech-lead-backend | Opus | 2 | process/adr-writing, backend/nestjs-patterns, backend/express-api-design, backend/node-service-standards, backend/api-contract-design, review/code-review-backend |
| tech-lead-mobile | Opus | 2 | process/adr-writing, frontend/react-native-expo-patterns, frontend/frontend-performance, review/code-review-frontend |

## Engineering — `agents/engineering/`

| Agent | Model | Concurrency | Additional skills to attach |
|---|---|---|---|
| react-developer | Sonnet | 3 | frontend/react-best-practices, frontend/frontend-performance, frontend/accessibility-standards |
| nextjs-developer | Sonnet | 3 | frontend/nextjs-app-router-patterns, frontend/react-best-practices, frontend/frontend-performance, frontend/accessibility-standards |
| react-native-developer | Sonnet | 3 | frontend/react-native-expo-patterns, frontend/frontend-performance, frontend/accessibility-standards |
| shopify-developer | Sonnet | 3 | frontend/shopify-theme-and-app-dev, frontend/react-best-practices, frontend/frontend-performance |
| nestjs-developer | Sonnet | 3 | backend/nestjs-patterns, backend/api-contract-design, backend/auth-and-security-basics, backend/observability-logging |
| node-express-developer | Sonnet | 3 | backend/express-api-design, backend/node-service-standards, backend/api-contract-design, backend/auth-and-security-basics, backend/observability-logging |
| database-engineer | Sonnet | 2 | backend/mongodb-schema-design, backend/postgres-schema-design, backend/background-jobs-and-queues, review/db-migration-review |
| devops-engineer | Sonnet | 2 | backend/observability-logging, backend/node-service-standards, oversight/risk-tracking |
| release-manager | Sonnet | 2 | process/release-management, process/status-reporting, oversight/risk-tracking |
| incident-responder | Opus | 2 | process/incident-response, backend/observability-logging, qa/bug-report-standards |

## Data & AI — `agents/data/`

| Agent | Model | Concurrency | Additional skills to attach |
|---|---|---|---|
| analytics-engineer | Sonnet | 3 | data/analytics-instrumentation, frontend/react-best-practices, backend/observability-logging |
| data-engineer | Sonnet | 2 | data/data-pipeline-design, backend/mongodb-schema-design, backend/postgres-schema-design, backend/background-jobs-and-queues |
| ai-engineer | Opus | 2 | data/ai-llm-integration, backend/api-contract-design, backend/observability-logging |

## Review — `agents/review/`

| Agent | Model | Concurrency | Additional skills to attach |
|---|---|---|---|
| pr-reviewer-react | Sonnet | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/react-best-practices, frontend/accessibility-standards |
| pr-reviewer-nextjs | Sonnet | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/nextjs-app-router-patterns, frontend/frontend-performance |
| pr-reviewer-react-native | Sonnet | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/react-native-expo-patterns |
| pr-reviewer-shopify | Sonnet | 4 | review/pr-review-protocol, review/code-review-frontend, frontend/shopify-theme-and-app-dev |
| pr-reviewer-nestjs | Sonnet | 4 | review/pr-review-protocol, review/code-review-backend, backend/nestjs-patterns, backend/auth-and-security-basics |
| pr-reviewer-node-express | Sonnet | 4 | review/pr-review-protocol, review/code-review-backend, backend/express-api-design, backend/node-service-standards |
| pr-reviewer-database | Sonnet | 4 | review/pr-review-protocol, review/db-migration-review, backend/mongodb-schema-design, backend/postgres-schema-design |
| ux-design-reviewer | Sonnet | 4 | review/ux-review-heuristics, frontend/accessibility-standards |
| security-reviewer | Opus | 3 | review/security-review-checklist, backend/auth-and-security-basics |
| performance-reviewer-web | Sonnet | 3 | review/pr-review-protocol, frontend/frontend-performance, frontend/nextjs-app-router-patterns |
| performance-reviewer-mobile | Sonnet | 3 | review/pr-review-protocol, frontend/frontend-performance, frontend/react-native-expo-patterns |
| performance-reviewer-backend | Sonnet | 3 | review/pr-review-protocol, backend/backend-performance, backend/mongodb-schema-design, backend/postgres-schema-design |

## QA — `agents/qa/`

| Agent | Model | Concurrency | Additional skills to attach |
|---|---|---|---|
| qa-engineer-web | Sonnet | 3 | qa/test-plan-writing, qa/e2e-web-testing, qa/bug-report-standards, qa/regression-strategy |
| qa-engineer-mobile | Sonnet | 3 | qa/test-plan-writing, qa/mobile-app-testing, qa/bug-report-standards, qa/regression-strategy |
| qa-engineer-api | Sonnet | 3 | qa/test-plan-writing, qa/api-testing, qa/bug-report-standards, qa/regression-strategy |
| bug-triager | Sonnet | 5 | process/bug-triage, qa/bug-report-standards |
| test-automation-engineer | Sonnet | 3 | qa/e2e-web-testing, qa/mobile-app-testing, qa/api-testing, qa/regression-strategy |

## Oversight — `agents/oversight/`

Private visibility recommended (assignable by owners/admins only) so audits stay independent.

| Agent | Model | Concurrency | Additional skills to attach |
|---|---|---|---|
| program-tracker | Sonnet | 1 | process/status-reporting, oversight/quality-metrics-reporting, oversight/risk-tracking |
| engineering-auditor | Opus | 1 | oversight/delivery-audit-method, review/code-review-frontend, review/code-review-backend |
| qa-auditor | Opus | 1 | oversight/delivery-audit-method, qa/test-plan-writing, qa/regression-strategy |
| product-auditor | Opus | 1 | oversight/delivery-audit-method, process/prd-writing, process/acceptance-criteria |
| business-evaluator | Opus | 1 | oversight/delivery-audit-method, oversight/quality-metrics-reporting |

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
