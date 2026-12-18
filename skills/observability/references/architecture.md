# Portable observability architecture

How to build a low-friction, production-grade OpenTelemetry + wide-event setup in **any language** (.NET, TypeScript, Java, Python, Go, Rust). Every pattern below fixes a concrete failure mode encountered in real multi-service production codebases.

## 1. Two-module split: facade vs wiring

Separate the tiny API that domain code calls from the host/SDK setup that exports telemetry:

1. **Telemetry facade** (e.g. `<App>.Telemetry`, `packages/telemetry`, `internal/telemetry`):
   - **Zero framework or exporter dependencies** (only the language's tracing API or stdlib diagnostics).
   - Owns the single tracer / `ActivitySource` in the repository.
   - Exposes three public primitives:
     - `enrich(key, value)` — adds primitive business context to the current unit of work's root span.
     - `setRequestContext(key, value)` — adds request-identity fields to the root span, the active span, and every child span started later in the unit of work.
     - `traced(fn)` / `Traced.RunAsync` — wraps a method body at its definition when it genuinely needs its own span or root unit of work.
   - Domain and feature libraries depend **only** on this facade, keeping them free of web frameworks, OTel exporters and vendor packages.
2. **Service wiring** (e.g. `<App>.ServiceDefaults`, `src/telemetry/sdk.ts`, `internal/observability`):
   - Configures OpenTelemetry resource attributes (`service.name`, `service.version`, `vcs.ref.head.revision`, `deployment.environment.name`, `cloud.region`), instrumentation, exporters and sampling in one call at service startup.
   - Registers the HTTP middleware (ahead of exception handlers), span processor, batch-job base class, error-response correlation (`traceId` / `requestId`), and noisy-logger filters.

## 2. The Unit of Work lifecycle

A **unit of work** is one inbound HTTP request, one background job tick, one batch item, one consumed message, or one CLI run. Every unit of work opens a `UnitOfWork` bound to its root span and stored in request-scoped async context (`AsyncLocal`, `AsyncLocalStorage`, `contextvars`, `context.Context`, OTel `Context`).

Design invariants every language implementation must uphold:

- **Guard against outliving work.** Store an `ended` flag on the `UnitOfWork` and flip it on disposal/close. If a fire-and-forget task (`Task.Run`, detached Promise/goroutine) outlives the request, it still inherits the async context — checking `ended` ensures it sees `current = null`, cannot write to an already-exported root span, and starts its own root unit of work if it calls `traced()`.
- **Exactly one framework `outcome`.** On close, the unit of work records `outcome` on the root span:
  - `"success"` — normal completion or `2xx`/`3xx`/`4xx` response (including exceptions mapped by an app handler to `4xx`, such as `KeyNotFoundException` -> `404`).
  - `"error"` — `5xx` response or escaped non-cancellation exception. Also marks root span status `ERROR` and records `error.type`.
  - `"cancelled"` — client aborted the request or the host is shutting down (`OperationCanceledException` / `AbortError` / `context.Canceled`) without a `5xx` response. Never mark cancellation as `ERROR`.
- **Distinguish timeouts from cancellations.** Many runtimes report HTTP client timeouts as a cancellation subclass (e.g. .NET's `TaskCanceledException` wrapping `TimeoutException`, Go's `context.DeadlineExceeded`, JS `TimeoutError`). Treat timeouts as failures (`"error"`), not `"cancelled"`.
- **Read exceptions handled by middleware.** Place the wide-event middleware **ahead** of the framework's exception handler so its `finally` sees the final HTTP status code AND can inspect the handled exception (e.g. ASP.NET Core `IExceptionHandlerFeature`, Hono `c.error`). Decide `"error"` vs `"success"` from the final status code, not when the exception is first thrown.
- **Preserve domain `error.type` on non-exception `5xx`.** Some server instrumentations (notably ASP.NET Core) overwrite `error.type` with the HTTP status string (`"500"`, `"502"`, `"503"`) when ending the server span. When a gateway/BFF returns `502` because a downstream response was malformed or contradictory (with no exception thrown), stashing the enriched `error.type` and restoring it in the span processor's `OnEnd` preserves the real failure code (e.g. `missing_quota`, `unexpected_status`).
- **One wide event per service hop.** In a multi-service call (Browser -> BFF -> Microservice -> External API), do not merge hops. Each service emits its own complete wide event on its own server root span, correlated by W3C `traceparent`.

## 3. Narrow traced layers (three places only)

`enrich()` and `setRequestContext()` reach the root span from anywhere in the call chain via async context — **you never need a manual span just to add fields**.

Use manual spans (`traced` / `Traced.RunAsync` / `@WithSpan`) in **three places only**:

1. **Non-HTTP roots:** background jobs, reconciliation loops, queue consumers, startup migrations, CLI entry points. Without an HTTP request there is no unit of work; calling `traced` outside any unit of work opens one with span kind `CONSUMER` by default (so backends like Application Insights place it in `requests` alongside HTTP traffic).
2. **Uninstrumented I/O:** gateways over protocols or SDKs without OpenTelemetry auto-instrumentation (LDAP, XML-RPC, custom binary protocols, file shares).
3. **Slow or independently failing sub-steps** genuinely worth their own bar in the waterfall.

Leave everything else unspanned:
- **Never double-trace instrumented I/O:** HTTP clients, SQL/ORM drivers (Npgsql, SqlClient, JDBC, Prisma/pg), Redis and gRPC instrumentations already emit spans.
- **Never wrap handlers, endpoints or use cases by default:** the HTTP server span already covers them.
- **Never trace pure computation:** domain state transitions, parsers and mappers stay unspanned.

## 4. Per-item linked roots for batch jobs and queues

Inside a periodic sweep or batch consumer, wrapping each item in a normal child span shares the tick's root span — every item's `enrich()` overwrites the previous item's fields, and one item's failure blurs the batch outcome.

Give every batch job a small base class or helper (like `PeriodicBatchJob<TItem>`) that creates **two levels of root units of work**:

1. **Tick root (`{Job}.Tick`, kind `CONSUMER`):** reads due items, enriches tick-level counts (`due_count`, `settled_count`), and records tick-level errors.
2. **Per-item root (`{Job}.Process`, kind `CONSUMER`):** one independent, unparented root span per item, carrying a **Span Link** to the tick root (or the producer's span context for a queue message). Each item carries its own entity ID and outcome; a failing item fails only its own event and the tick continues.

**Two subtle ordering rules that prevent cross-contamination:**
- **Detach before starting.** Clear the current `UnitOfWork` and active span context **before** starting the item's root span. Otherwise the span processor's `OnStart` copies the tick's `RequestContext` fields onto the item's root.
- **Always open the item's `UnitOfWork`, even if the span is unsampled (`null`).** Otherwise an unsampled item falls back to the tick's `UnitOfWork` and writes its fields into the tick's event.

## 5. Framework outcome vs domain outcome

Keep transport health separate from domain decisions:

- **Framework / middleware sets:** `outcome`, `http.*`, span status, and exception `error.type`.
- **Domain code sets:** domain outcome fields (`operation.outcome`, `target_system.outcome`, `downstream.failure`, `auth.decision`, `auth.denied_reason`, `auth.failure`) on **every** exit path — including early returns (`401`, `403`, `404`, `409`, `503`) that never reach a downstream system.
- **Explicit literal codes, never `enum.ToString()`.** Map domain states/errors to fixed `snake_case` string literals via an exhaustive switch/match. Renaming an internal type or enum member must never silently break production queries or alerts.
- **Consistent pass-through at gateways/BFFs.** When a downstream service returns a structured problem (e.g. `503 target_system_unavailable` vs `503 directory_unavailable`), the gateway records the same domain outcome and `error.type`, and maps expected `4xx` domain answers (`400`/`404`/`409`) without letting HTTP client spans pollute dependency failure alerts where appropriate.
- **Target system calls:** record `target_system.name` (owned by the service calling the external system), `target_system.outcome`, `target_system.method`, `target_system.attempts` (proving non-idempotent writes were not retried), and `target_system.failure` (`timeout`, `circuit_open`, `connection`, `http_status`, `auth`, `fault`, `invalid_response`). Alert on external dependency health using `target_system.outcome`, not HTTP `outcome`.

## 6. Privacy, cardinality & exception hygiene

Prefer privacy by design over fragile regex redaction processors (which miss formats, add hot-path latency, and can throw timeout exceptions inside span `OnEnd`):

- **Technical IDs only.** Record opaque IDs (`actor.id`, `tenant.id`, `operation.id`). Never record names, emails, national IDs, usernames, passwords, tokens, auth headers, SQL parameters, or request/response bodies in attributes, span names, or hand-written messages.
- **Authenticate before recording route/scope IDs.** Record `tenant.id` / `org.id` **after** authentication succeeds and **before** authorization decides. That way `403` refusals carry the target tenant, while anonymous `401` probes (`/api/tenants/pii@example.com/...`) never inject attacker-controlled PII or unbounded cardinality into telemetry.
- **Never export raw `Exception.Message` automatically.** Exception messages frequently contain the failing input (an email, SSN, SQL row detail, or full URL). Configure exception recording so span exception events contain the **exception type name** and a **message-free stack trace that preserves the full inner/cause exception chain** (`---> InnerExceptionType\nstack...`). Set `error.message` only by hand with a sanitized summary.
  - Dedupe exception events across nested spans (e.g. `WeakMap` / `ConditionalWeakTable`) so a rethrown exception creates one exception event at its origin and `ERROR` status + `error.type` only on ancestors.
- **Primitive-only `enrich()` overloads.** Accept only `string`, numeric, and `boolean` primitives under flat dotted `snake_case` keys (`context.entity.field`). Reject nested objects at compile time where the language allows.
- **Suppress duplicate framework logs.** Filter out framework loggers that repeat span data alongside raw exception messages, full URLs, or SQL statements (e.g. ASP.NET Core `ExceptionHandlerMiddleware`, `Polly`, `HttpClient`, `EF Core`, `Npgsql`; equivalent SQL/HTTP debug loggers in other stacks).

## 7. Schema as source of truth & mechanical guardrails

Human review alone does not prevent drift. Enforce invariants mechanically in build/CI:

1. **Banned APIs:** fail the build on direct tracer/span creation (`ActivitySource`, `Tracer`, `startSpan`) or stdout writes (`Console.Write*`, `console.log`, `System.out`, `print`, `fmt.Print*`) outside the telemetry module.
2. **Wiring & dependency boundaries:** architecture tests verifying every executable host wires service defaults and the telemetry facade has zero external dependencies.
3. **Schema-drift check:** a fast static test or lint script that extracts every string-literal key passed to `enrich(...)` and `setRequestContext(...)` across production code and fails if any key is missing from `docs/observability.md`'s schema table.

## 8. Proving telemetry beside behaviour

- Assert important telemetry fields (outcome codes, alert triggers, error types, identity fields) **in feature / integration tests beside the behaviour they describe**, not in telemetry-only unit tests that mock the world.
- **Parallel-safe HTTP test harness:** to prevent process-global span listeners from flaking under parallel test execution or picking up in-process fake servers:
  1. Inject a fresh random W3C `traceparent` (`00-<traceId>-<parentSpanId>-01`) per HTTP request from the test client.
  2. Capture completed `SERVER` spans keyed by their `parentSpanId`.
  3. Register the test listener **after** host startup so the app's own `OnEnd` span processors (such as `error.type` restoration) run first.
  4. Await the span's completion after reading the HTTP response (server spans can end slightly after the response body flushes).
- **Non-HTTP unit-of-work test helper:** unit tests of external adapters or job steps run outside an HTTP request, where `enrich()` is a no-op unless a `UnitOfWork` is active. Wrap adapter/job tests in a tiny helper that opens a root unit of work and returns its captured span so failure, throttled, skipped and superseded telemetry paths are proven too.
