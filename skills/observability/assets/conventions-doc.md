# Observability

<!--
Template for the project's conventions doc. Fill every section from what was
actually built, delete these comments, and keep it short. Every literal key
emitted by `enrich()` / `setRequestContext()` must appear in the Schema or
Request context table below (checked by the schema-drift test).
-->

Last swept: <YYYY-MM-DD>

<!-- Updated on the day of the setup PR and on every maintenance pass. -->

## Where telemetry goes

<!-- Backend, how it was chosen (found, chosen, defaulted), the env vars that configure it, what happens with none set, and stdout policy outside local dev. -->

| Variable | Purpose |
| --- | --- |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | |
| `OTEL_EXPORTER_OTLP_HEADERS` | |
| `OTEL_SERVICE_NAME` | |
| `OTEL_RESOURCE_ATTRIBUTES` | |
| `SERVICE_VERSION` | |
| `COMMIT_SHA` | |

### Viewing traces locally

<!-- The one command that starts a local OTLP viewer, and the URL to open. -->

## Tracing

<!-- Where the tiny telemetry facade lives (zero-exporter dependency), one example of enriching the current wide event without opening a span, and one example of wrapping an uninstrumented call. -->

### When to open a span

Open a manual span in **three places only**:

1. **Non-HTTP roots** (background jobs, consumers, scheduled loops) — defaults to `CONSUMER` and opens a unit of work. Periodic/batch jobs emit one linked `CONSUMER` root per item so items never overwrite each other's fields.
2. **Uninstrumented I/O** (protocols/SDKs without official OpenTelemetry instrumentation).
3. **Slow or independently failing sub-steps** worth their own bar in the waterfall.

Leave everything else alone: do not double-trace instrumented HTTP/DB/queue calls, do not wrap handlers/services by default, and do not trace pure computation.

### Enforcement

<!-- Banned APIs / lint rules (direct tracer creation, stdout), architecture tests (host wiring, zero-dep facade, schema-drift check), and the parallel-safe wide-event test helper. -->

### Request context

Set request-identity fields once known — **after authentication** (never record unvalidated route/header IDs on `401`), and **before authorization** (so `403` refusals carry the target tenant/scope). Copied onto the root span, active span, and every child span.

| Field | Set where |
| --- | --- |
| `request.id` | |
| `actor.id` | |
| `tenant.id` | |

### Sampling

<!-- "Every trace is kept" (explicitly disabling vendor head samplers like Azure Monitor's 5 traces/sec default), or the tail-sampling Collector and rules. -->

### Clients

<!-- Browser, mobile and edge apps: SDK, which origins get `traceparent`, where they export to, how they flush, and consent rule. Delete if there are none. -->

## Wide events

<!-- Where the wide event lives (default: the root span — `SERVER` for HTTP, `CONSUMER` for jobs/batch items — or a logged JSON event beside it if the backend is log-first and why). Where the middleware/facade live and how `outcome` (`success` / `error` / `cancelled`) is decided. -->

### Schema

Every literal key passed to `enrich()` in `src/` must be listed here.

| Field | Meaning | When present |
| --- | --- | --- |
| `outcome` | `success`, `error` (`5xx` or unhandled non-cancellation failure), or `cancelled` (client abort / host stop, never timeout) | Always |
| `error.type` | Exception class name or domain failure code | On `error` (and mapped downstream failures) |

### Exception & privacy hygiene

<!-- How raw exception messages are suppressed while keeping `error.type` and inner-cause stack traces, which noisy framework loggers are filtered out, and which PII fields are deliberately excluded. -->

## Gaps & baselines

<!-- Only while adopting an existing codebase: lint baselines and known differences from the target. Delete when empty. -->

## Deliberately left out

<!-- Runtimes that cannot be traced and fields excluded for privacy, each with its reason. -->

## Background

- The `logging-best-practices` agent skill by Boris Tane, which sets this project's wide-event rules
- [Logging Sucks](https://loggingsucks.com/) by Boris Tane
- [Observability wide events 101](https://boristane.com/blog/observability-wide-events-101/) by Boris Tane
- [Canonical log lines](https://stripe.com/blog/canonical-log-lines) on the Stripe blog
