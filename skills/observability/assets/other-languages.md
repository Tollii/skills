# Python, Go and Rust

The exact same architecture from [references/architecture.md](../references/architecture.md) mapped to Python, Go and Rust idioms: zero-dependency facade, `UnitOfWork` lifecycle (`success`/`error`/`cancelled`), narrow manual spans, linked per-item batch roots, exception-message hygiene, mechanical guardrails, and in-memory span tests.

---

## Python (FastAPI / Starlette / Celery / ARQ)

- **Facade (`app/telemetry/__init__.py`):** depends only on `opentelemetry-api` + `contextvars`.
  - Store `UnitOfWork(root: Span, fields: dict[str, Primitive], ended: bool)` in `ContextVar[UnitOfWork | None]("unit_of_work", default=None)`.
  - `enrich(key: str, value: str | int | float | bool | None)` writes to `active_unit().root.set_attribute(key, value)`.
  - `set_request_context(key, value)` updates `unit.fields`, `unit.root`, and `trace.get_current_span()`.
  - `@traced(name=..., kind=...)` decorator (sync + async) wraps non-HTTP roots (`SpanKind.CONSUMER`), uninstrumented I/O, and slow sub-steps; treats `asyncio.CancelledError` as `outcome = "cancelled"` (while `TimeoutError` / `httpx.TimeoutException` is `"error"`).
  - `run_linked_root(name, fn)` resets the `ContextVar` to `None` **before** `tracer.start_as_current_span(name, context=Context(), kind=SpanKind.CONSUMER, links=[Link(outer.get_span_context())])` so batch items never inherit tick fields.
  - **Exception hygiene:** record `error.type = type(exc).__name__` and add an `exception` event with `exception.message = type(exc).__name__` and a message-free stack/cause chain built via `traceback.format_tb(exc.__traceback__)` walking `__cause__` / `__context__` (never `str(exc)`).
- **Wiring (`app/observability/sdk.py`):** registers `RequestContextSpanProcessor` (`on_start` copies `unit.fields`), `OTLPSpanExporter` when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, ASGI wide-event middleware placed outermost (ahead of exception handlers), and official instrumentors (`FastAPIInstrumentor`, `HTTPXClientInstrumentor`, `PsycopgInstrumentor` / `SQLAlchemyInstrumentor`). Suppress noisy SQL/HTTP loggers (`sqlalchemy.engine`, `httpx`).
- **Guardrails:** `ruff` rules `T20` (no `print`), `TID251` (`banned-api` banning `opentelemetry.trace.get_tracer` outside `app/telemetry`), plus a `pytest` schema-drift test extracting literal keys passed to `enrich` / `set_request_context` via `ast` and checking `docs/observability.md`.
- **Tests:** `opentelemetry.sdk.trace.export.in_memory_span_exporter.InMemorySpanExporter` with per-request random `traceparent` headers.

---

## Go (`net/http`, workers)

- **Facade (`internal/telemetry`):** depends only on `go.opentelemetry.io/otel/trace` + stdlib.
  - Carry `*UnitOfWork` inside `context.Context` (with a `sync.Mutex` protecting `fields` and an `atomic.Bool` for `ended`, because concurrent goroutines share the request context).
  - Typed helpers: `EnrichString(ctx, k, v)`, `EnrichInt64(ctx, k, v)`, `EnrichFloat64(ctx, k, v)`, `EnrichBool(ctx, k, v)`, and `SetRequestContext(ctx, k, v)`.
  - `RunRoot(ctx, name, fn)` for background jobs/consumers opens a `trace.SpanKindConsumer` root; `RunLinkedRoot(ctx, name, fn)` uses `trace.WithNewRoot()` + `trace.WithLinks(trace.LinkFromContext(ctx))` and strips the outer `UnitOfWork` from `ctx` **before** `tracer.Start`.
  - **Cancellation vs timeout:** `errors.Is(err, context.Canceled)` sets `outcome = "cancelled"` without `codes.Error`; `errors.Is(err, context.DeadlineExceeded)` sets `outcome = "error"`.
  - **Exception/error hygiene:** never pass `err.Error()` directly to `span.SetStatus` or `span.RecordError` when errors may wrap user input; record `error.type` (reflect type or sentinel code) and sanitized stack/type chain.
- **Wiring (`internal/observability`):** called once from `main()`, configures `sdktrace.TracerProvider`, W3C `propagation.TraceContext{}` (no Baggage), `otlptracehttp` when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, `RequestContextProcessor` (`OnStart`), and an outermost `http.Handler` middleware wrapping `http.ResponseWriter` to observe the final status code.
- **Guardrails:** `golangci-lint` with `forbidigo` (ban `fmt.Print*`, `log.Print*` outside `main`) and `depguard` (ban `go.opentelemetry.io/otel` outside `internal/telemetry` and `internal/observability`), plus a `go/ast` test verifying literal keys passed to `Enrich*` / `SetRequestContext` exist in `docs/observability.md`.
- **Tests:** `go.opentelemetry.io/otel/sdk/trace/tracetest.NewInMemoryExporter()` with per-request random `traceparent` headers.

---

## Rust (`axum` / `tower` / `tokio`)

- **Facade (`crates/telemetry`):** tiny crate exposing `enrich_str`, `enrich_i64`, `enrich_f64`, `enrich_bool`, `set_request_context`, and `run_linked_root` over `opentelemetry::Context` (or a `task_local!` `Arc<UnitOfWork>` with `Mutex` + `AtomicBool` `ended` guard). Domain crates depend only on `crates/telemetry`.
- **Wiring (`crates/service-defaults`):** configures `SdkTracerProvider`, `TraceContextPropagator`, `opentelemetry-otlp` when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, a `SpanProcessor` copying `RequestContext` fields in `on_start`, and an outermost `tower::Layer` that opens `UnitOfWork`, records `outcome` (`"success"`, `"error"` on `5xx`, `"cancelled"` on dropped future before response), and attaches `trace_id` to error responses.
- **Batch items:** start each item in `Context::new()` with `SpanBuilder::with_kind(SpanKind::Consumer)` and `Link::new(tick_span_context, ...)`, detaching the tick's `UnitOfWork` first.
- **Guardrails:** `clippy.toml` `disallowed-macros` (`println!`, `eprintln!`, `dbg!`) and `disallowed-types` (`opentelemetry::global::BoxedTracer` outside `crates/telemetry`), plus an integration test checking literal `enrich_*` keys against `docs/observability.md`.
- **Tests:** `opentelemetry_sdk::testing::trace::InMemorySpanExporter` with per-request random `traceparent` headers.
