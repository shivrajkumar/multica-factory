---
name: observability-logging
description: Structured logging (pino), consistent levels, per-request correlation ids propagated across services, RED metrics, health endpoints, symptom-based alerting, and OpenTelemetry tracing. Use when adding logging, metrics, tracing, or debugging production behavior.
---

# Observability and Logging

Apply when instrumenting a service or diagnosing production behavior. The goal is to answer "what happened to this request?" quickly, without leaking sensitive data.

## Structured JSON logs

- Log **structured JSON** with **pino** (fast, low overhead). No `console.log`, no string-concatenated messages.
- Attach context as fields, not interpolated text, so logs are queryable:

```ts
logger.info({ userId, orderId, durationMs }, 'order created');
```

- Configure one logger, pretty-print in dev only; JSON to stdout in production (let the platform ship it).

## Levels used consistently

- **fatal** — the process is going down. **error** — a request/operation failed and needs attention. **warn** — recoverable/degraded (retry, fallback used). **info** — significant business events and the per-request summary. **debug** — developer detail, off in production.
- Don't log expected control flow at `error`. Don't hide real failures at `debug`. Set the level via config.

## One line per request + correlation id

- Emit **one summary log line per request** with method, route, status, duration, and identifiers — plus separate lines for notable events.
- Generate or accept a **request/correlation id** at the edge (`X-Request-Id`), attach it to the logger for that request (pino child logger / async local storage), and **propagate it downstream** (outbound HTTP headers, job payloads, queue messages) so a single id traces a request across services.

```ts
const reqLogger = logger.child({ requestId: req.id });
```

## No PII or secrets in logs

- **Never log** passwords, tokens, API keys, full card numbers, or PII. Configure pino **redaction** for sensitive paths (`authorization`, `password`, `req.headers.cookie`, `*.ssn`).
- Redact by default and allowlist what's safe, rather than hoping no one logs a secret.

## Error capture

- Log errors with the **stack trace and context** (the ids above, the operation, safe inputs). Serialize `Error` objects properly (pino's `err` serializer) so the stack survives.
- Integrate an error tracker (Sentry or equivalent) for aggregation, grouping, and alerting on new/spiking errors — with the same redaction rules.

## Metrics that matter (RED)

Instrument the **RED** method for every service and key endpoint:

- **Rate** — requests per second.
- **Errors** — failed requests per second (and error rate %).
- **Duration** — latency distribution (p50/p95/p99, not just average).

Export via Prometheus/OpenTelemetry metrics. Add a few domain metrics (queue depth, job age — see `background-jobs-and-queues`) and resource saturation (CPU, memory, DB pool usage).

## Health endpoints

- `GET /healthz` (liveness) and `GET /readyz` (readiness, checks dependencies) — see `node-service-standards`. Keep them cheap and out of the noisy request logs.

## Alert on symptoms, not causes

- Alert on **user-visible symptoms**: elevated error rate, p99 latency breach, readiness failing, SLO burn, queue backlog/age. These map to "users are hurting."
- Avoid alerting on individual causes (one CPU spike, a single restart) that don't affect users — that's dashboard territory and creates alert fatigue.
- Every alert should be actionable and point to a runbook.

## Tracing (OpenTelemetry) when multi-service

- For multi-service/distributed systems, add **OpenTelemetry** tracing: propagate trace context (W3C `traceparent`) across service and queue boundaries so one trace spans the whole request path.
- Instrument HTTP servers/clients, DB calls, and queue operations. Correlate the trace id with your log `requestId` so logs, metrics, and traces line up.
- Sample sensibly (head/tail sampling) to control volume while keeping error traces.

## Anti-patterns

- `console.log`, unstructured/interpolated messages you can't query.
- No correlation id, or one that stops at the service boundary.
- Logging secrets/PII; unredacted request/response dumps.
- Averages-only latency (hides tail); no p95/p99.
- Alerting on causes/noise instead of user-facing symptoms; alerts with no runbook.
- Errors logged as bare strings, losing the stack.
