# PR 1: tracing and unit of work

Branch: `observability/tracing`, from the default branch. Read [architecture.md](architecture.md) first for the two-module split and lifecycle invariants.

## What to build

### 1. Zero-dependency facade + one-call SDK wiring

- Put the tiny API (`traced`, `setRequestContext`, `enrich` / internal `UnitOfWork`) in a standalone module or package with zero web-framework or exporter dependencies so domain libraries can depend on it safely.
- Put OpenTelemetry SDK setup, exporters, resource attributes (`service.name`, `service.version`, `vcs.ref.head.revision`, `deployment.environment.name`, `cloud.region`), instrumentation packages, span processor, and error-response correlation (`traceId` / `requestId`) in one service-wiring module loaded first at startup.
- Keep the app running (and still creating spans for tests) when no OTLP or vendor endpoint is set.
- Start from [assets/dotnet.md](../assets/dotnet.md), [assets/typescript.md](../assets/typescript.md), [assets/java.md](../assets/java.md), or [assets/other-languages.md](../assets/other-languages.md).

### 2. One tracing helper, applied at the definition — in three places only

The facade module is the **only** file that owns a tracer / `ActivitySource`. When a method needs its own span, wrap its definition (or make its body the helper call), never mid-method or at call sites:

```ts
export const readGroupNames = traced("ldap.read_group_names", async (tenantId: string) => {
  // LDAP has no OpenTelemetry instrumentation; without this span the time is invisible.
});
```

Use manual spans in **three places only**:

1. **Non-HTTP roots:** background jobs, reconciliation loops, queue consumers, startup migrations, CLI entry points. Called outside any unit of work, the helper opens a root `UnitOfWork` with span kind `CONSUMER` by default.
2. **Uninstrumented I/O:** adapters over protocols or SDKs that have no OpenTelemetry instrumentation package (LDAP, XML-RPC, custom binary protocols).
3. **Slow or independently failing sub-steps** genuinely worth their own bar in the trace waterfall.

**Leave everything else unspanned:**
- **Never double-trace instrumented I/O:** official `OpenTelemetry.Instrumentation.*` / OTel auto-instrumentation packages already span HTTP clients, SQL/ORM drivers, Redis and gRPC.
- **Never wrap handlers, endpoints or use cases by default:** the HTTP server span already covers them; enrich it via `enrich()` instead.
- **Never trace pure computation:** domain transitions, parsers and mappers stay unspanned.

**Batch jobs and queue consumers:** inside a periodic tick or batch handler, a normal child span shares the tick's root so items overwrite each other's fields. Build a small batch-job base (like `PeriodicBatchJob<TItem>`) that gives the tick its own root (`{Job}.Tick`) and each item its own unparented `CONSUMER` root (`{Job}.Process`) linked via OTel **Span Link** to the tick root. Always detach the outer `UnitOfWork` **before** starting the item span, and always open the item's `UnitOfWork` even if the span is unsampled (`null`).

### 3. Span names and health-probe filtering

- Span names are stable and low-cardinality (`Class.Method`, `module.operation`, or the route pattern). Put IDs in attributes, never in span names. Use OpenTelemetry semantic conventions where one exists (`http.*`, `rpc.*`, `db.*`, `error.type`).
- Filter out health probes (`/health`, `/alive`) and static assets (paths with file extensions outside `/api/*`) so they do not flood traces, while keeping API routes that legitimately contain dots (e.g. hostnames or versions under `/api/*`) traced.

### 4. Request context on every span

Store request-identity fields in the active `UnitOfWork` (`AsyncLocal`, `AsyncLocalStorage`, `contextvars`, `context.Context`, or OTel `Context`) and register a span processor that copies them onto every child span as it starts. Because `OnStart` only sees spans started *after* a field is set, `setRequestContext` also writes directly to the root span and active span.

Typical request-context fields:
- `request.id` (HTTP requests only)
- `actor.id` / `user.id` (technical ID once authenticated; forwarded across internal service hops)
- `tenant.id` / `org.id` (set **after** authentication and **before** authorization, so `403` carries it and anonymous `401` probes never inject unvalidated route values)
- main entity ID (e.g. `operation.id` once created or loaded)

Keep HTTP attributes (`http.route`, `http.response.status_code`) on the root server span only; do not copy them into request context.

### 5. Propagation

- **In:** extract W3C `traceparent` (and `tracestate`) in the server instrumentation/middleware so each service joins the caller's trace.
- **Out:** inject `traceparent` on every outgoing HTTP client call via official HTTP client instrumentation or the project's single `tracedFetch` wrapper.
- **Async work:** carry trace context on queue messages and link consumers to the producer's span context.
- **Baggage:** propagate `tracecontext` only to external systems; baggage can hold user data.
- **Clients:** browser, mobile and edge code inject `traceparent` strictly into calls to the project's own APIs (see [backend.md](backend.md#browser-mobile-and-edge)).

### 6. Mechanical guardrails

Enforce the invariants in build/CI so they cannot erode:

- **Ban raw tracer APIs outside the telemetry facade:** fail the build on direct `ActivitySource`, `Tracer`, `startSpan`, `startActiveSpan`, or `spanBuilder` use outside the single telemetry module.
- **Host wiring & zero-dependency facade:** add an architecture test verifying every executable host wires the service-defaults setup, and the telemetry facade gains no web-framework or exporter dependencies.
- For brownfield codebases with existing violations, land with a shrinking baseline ([adopt.md](adopt.md#lint-rules-on-an-existing-codebase)).

### 7. Sampling

Decide sampling in PR 1 and record it in `docs/observability.md`:

- **Default: keep every trace.** Set `OTEL_TRACES_SAMPLER=parentbased_always_on` (and explicitly override vendor defaults such as Azure Monitor's `TracesPerSecond = 5`).
- **When volume or cost requires sampling:** use Collector tail sampling with one decider as [wide-events.md](wide-events.md#sampling) describes, and take request/error counts from OpenTelemetry metrics.

## Prove it works

Build a parallel-safe in-memory span test harness (per-request random `traceparent` matching `parentSpanId`, listener registered after host startup, awaiting server span completion) and verify:

1. A traced HTTP request produces a root `SERVER` span and instrumented child spans carrying the request context; health probes and static files are excluded while `/api/*` paths with dots are traced.
2. An inbound request with `traceparent` continues that trace ID, and an outgoing call injects `traceparent`.
3. A non-HTTP root `traced` call opens its own `CONSUMER` unit of work; a batch job emits one linked `CONSUMER` root per item with zero `RequestContext` bleed from the tick.
4. A server error (`5xx` or escaped exception) marks the root span `ERROR`, while client cancellation sets `outcome = "cancelled"` without `ERROR`.
5. Error responses (e.g. RFC 9457 `ProblemDetails`) carry `traceId` (32-hex) and `requestId`, surviving custom app error handlers.

## Done when

- [ ] Mechanical guardrails run in CI and report zero violations.
- [ ] All five proof cases above pass reliably under parallel test execution.
- [ ] `docs/observability.md` exists and documents the backend, local viewer, facade/wiring split, traced layers, request-context table, sampling decision, and `Last swept`.
- [ ] The PR description names required env vars and anything deliberately left out.

## References

- [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
