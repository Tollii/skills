# Where telemetry goes

## The code stays vendor-neutral

Whatever the backend is, application code uses the OpenTelemetry SDK with the OTLP exporter, configured through the standard env vars:

- `OTEL_EXPORTER_OTLP_ENDPOINT`
- `OTEL_EXPORTER_OTLP_HEADERS`
- `OTEL_SERVICE_NAME`
- `OTEL_RESOURCE_ATTRIBUTES`

Keep vendor SDKs and agents out of application code so changing backend is a config change. With no endpoint set, the app must still start and run normally: spans still record and propagate (used by tests and offline runs), with console output only in local development (or only host startup/shutdown outside development so crash traces survive in container logs).

## Choosing the backend

Take the first case that applies:

1. **The project already sends telemetry somewhere, or its config names a backend.** Use that. Check its current docs for the OTLP endpoint and auth header.
2. **Nothing is chosen and someone is there to answer.** Ask one question, with your recommendation first.
3. **Nothing is chosen and nobody answers.** Go ahead with plain OTLP and no backend configured, and say so at the top of PR 1.

## What to recommend when nothing is chosen

In this order:

1. A tool the project already pays for that accepts OTLP, such as its error tracker or APM.
2. The hosting platform's own tracing, if it has one.
3. Otherwise a backend built for high-cardinality events, where any field can be queried without declaring it first. Wide events are only useful if you can filter and group by fields like `actor.id` or `operation.id`. Honeycomb, Axiom, and ClickHouse-based tools such as SigNoz are examples; the Grafana stack (Tempo/Loki) is the common self-hosted choice.

Pricing, free tiers and OTLP support change, so check current docs before naming one, and give the reason for the pick in a sentence.

## Azure Monitor and Application Insights

Application Insights fits the default design (root span as the event): `SERVER` and `CONSUMER` root spans become rows in `requests`, their attributes land in `customDimensions`, and KQL filters and groups by any of them (`requests | where tostring(customDimensions["tenant.id"]) == "..."`).

Hard-won pitfalls to handle explicitly:

- **Span kind decides the table.** Only `SERVER` and `CONSUMER` spans land in `requests`; `INTERNAL`, `CLIENT` and `PRODUCER` spans land in `dependencies`. Give every non-HTTP root unit of work (background job, batch item, queue consumer, startup task) kind `CONSUMER` by default.
- **Standalone exporter vs distro (.NET).** On .NET Aspire, prefer wiring `Azure.Monitor.OpenTelemetry.Exporter` (`UseAzureMonitorExporter`) rather than `Azure.Monitor.OpenTelemetry.AspNetCore` so Aspire's OpenTelemetry pipeline stays single-sourced and sampling stays explicit.
- **Default rate-limited sampling drops errors.** Both the Azure Monitor distro and `Azure.Monitor.OpenTelemetry.Exporter` default to `TracesPerSecond = 5` (in .NET, Node.js, Python; Java agent rate-limited since 3.4.0), silently dropping errors alongside successes. Override explicitly (`TracesPerSecond = null`, `SamplingRatio = 1.0F`) to keep 100% of traces until volume requires tail sampling.
- **Empty `exception.message` drops the whole exception item.** When suppressing `Exception.Message` for privacy, set `exception.message` to the exception type name, never `""`, or Application Insights silently drops the `exceptions` row.
- **Trace-based log sampling (.NET / Java).** Enabled by default in .NET and Java; on newer runtimes (e.g. .NET 11 random trace flags) it can drop every log written inside a span. Set `EnableTraceBasedLogsSampler = false` explicitly if host logs inside spans are expected, and verify on the wire.
- **Histograms flatten in `customMetrics`.** Azure Monitor stores OTel duration histograms as count, sum, min and max only — no buckets, so tail percentiles (p95/p99) cannot be computed from `http.server.request.duration`. Compute **availability and traffic** from the metric (safe under future trace sampling) and **tail latency** from `percentile(duration, 95)` over `requests` spans while keeping 100% of traces.
- **Silent export failures.** Exporter errors go to `EventSource` / internal diagnostics, not `ILogger`. A wrong connection string, blocked egress, or read-only `/tmp` (offline storage) drops 100% of telemetry silently. Document a post-deploy check verifying the new `service.version` appears in `requests`.
- **Limits & types.** Keep keys <= 150 chars and values <= 8,192 chars; cast numeric `customDimensions` with `todouble()` / `toint()` in KQL if exported as strings. Correlate error responses (e.g. RFC 9457 `ProblemDetails`) with the 32-hex `TraceId` matching Application Insights `operation_Id`.

Sampling in Application Insights, when volume later requires it, has two paths:

| | (a) Exporter/distro sampler | (b) Collector tail sampling |
| --- | --- | --- |
| **How** | Rate-limited or fixed-percentage in-app sampling | Vendor-neutral SDK (`parentbased_always_on`) -> OTLP Collector with `tail_sampling` -> Azure Monitor |
| **Keeps every error** | No; decides at request start and ignores upstream decisions | Yes, using the rules in [wide-events.md](wide-events.md#sampling) |
| **Portal counts** | Scaled via `itemCount` | `itemCount` stays 1; take availability/traffic counts from metrics |
| **Support** | Microsoft's | Community (Microsoft documents outcome-based sampling as needing a Collector) |

Without sampling, neither trade-off applies: keep every trace and portal counts stay exact. Record the decision in `docs/observability.md`.

## Local viewing

Give developers a one-command local OTLP viewer from day one and document it in `docs/observability.md`:
- **.NET Aspire:** `aspire start` + Aspire Dashboard (or CLI `aspire otel traces` / `aspire otel logs`).
- **Other stacks:** a single-container OTLP viewer such as Jaeger or Grafana's `otel-lgtm` image.

## Browser, mobile and edge

Clients and constrained runtimes follow the same rules as servers: one setup module loaded first, spans at the definition, root span as the wide event, propagation, no stray `console.*`. What differs is that client code runs outside your control, cannot hold secrets, and may be suspended at any moment:

- **SDK:** `@opentelemetry/sdk-trace-web` (fetch/XHR instrumentations) in the browser, Swift/Android OTel SDKs on mobile, or the platform's supported OTLP-over-fetch exporter on edge workers.
- **Units of work:** page loads, navigations, and user actions that trigger backend work (submits, purchases) each get a root span enriched with the same field names the backend uses (`tenant.id`, `operation.kind`, `operation.id` once returned).
- **Propagate only to your own APIs:** inject `traceparent` strictly into your own backend origins (browser: `propagateTraceHeaderCorsUrls`), never third parties. Cross-origin APIs must allow `traceparent` and `tracestate` in CORS.
- **No secrets in the client:** never embed backend API keys or Application Insights connection strings in a bundle or app. Export through an endpoint you control (a BFF proxy route or Collector) with rate limits.
- **Flushing:** flush on `visibilitychange` to hidden using `fetch` `keepalive` or `sendBeacon` in browsers, `waitUntil` on edge workers, and background transitions on mobile.
- **Privacy and consent:** strip query strings and fragments from URLs, never record form inputs, use technical IDs only, and start the SDK only after consent where required.
- **Sampling:** if the client samples healthy sessions, servers follow its decision via `traceparent`; set the client share deliberately.
- **Proof:** an in-memory exporter test in the client's test runner showing a root span with children, `traceparent` injected on calls to your API, and **no** `traceparent` on third-party calls.

Clients can land in PR 1 or their own `observability/client-tracing` branch when large enough to review separately. If a runtime cannot be instrumented yet, record it under "Deliberately left out" in `docs/observability.md` rather than shipping a setup that silently emits nothing.

## References

- [OTLP exporter configuration](https://opentelemetry.io/docs/languages/sdk-configuration/otlp-exporter/)
- [General SDK configuration](https://opentelemetry.io/docs/languages/sdk-configuration/general/)
- [Azure Monitor OpenTelemetry sampling](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-sampling)
- [OpenTelemetry client-side apps](https://opentelemetry.io/docs/platforms/client-apps/)
