# Sources and credit

This skill arranges established OpenTelemetry and wide-event practices into a portable workflow. When someone asks why a rule exists or wants deeper detail, point them to the source rather than guessing.

## Wide events

The wide-event content model is the work of [Boris Tane](https://x.com/boristane). His `logging-best-practices` skill is embedded verbatim in [`vendor/logging-best-practices`](../vendor/logging-best-practices/SKILL.md) (MIT; source revision in its [UPSTREAM.md](../vendor/logging-best-practices/UPSTREAM.md)).

| Source | Used for |
| --- | --- |
| [Logging Sucks](https://loggingsucks.com/) by Boris Tane | Why scattered log lines fail in distributed systems, what a wide event contains, tail-sampling rules, and "ideally, your wide events ARE your trace spans" |
| [Observability wide events 101](https://boristane.com/blog/observability-wide-events-101/) by Boris Tane | Building the wide event as attributes on the root span (the default in this skill) |
| [Canonical log lines](https://stripe.com/blog/canonical-log-lines) on the Stripe blog | One information-dense structured record per request per service hop |
| [`logging-best-practices`](https://github.com/boristane/agent-skills) by Boris Tane (MIT) | Event content, cardinality, and business-context rules (`vendor/logging-best-practices/`) |

## Tracing, backends and runtimes

| Source | Used for |
| --- | --- |
| [OpenTelemetry documentation](https://opentelemetry.io/docs/) | SDK setup, exporters, span links, context propagation, baggage |
| [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/) | Standard attribute names (`http.*`, `rpc.*`, `db.*`, `error.type`, `vcs.*`, `deployment.*`, `cloud.*`) |
| [SDK environment variables](https://opentelemetry.io/docs/languages/sdk-configuration/) | Vendor-neutral `OTEL_*` configuration |
| [W3C Trace Context](https://www.w3.org/TR/trace-context/) | `traceparent` and `tracestate` headers |
| [OpenTelemetry Collector `tail_sampling` processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor) | Outcome-based tail sampling (`boolean_attribute`, `status_code`, `latency`, `decision_wait`, single-instance routing) |
| [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/) and [.NET Aspire service defaults](https://learn.microsoft.com/en-us/dotnet/aspire/fundamentals/service-defaults) | `Activity` / `ActivitySource`, `AddServiceDefaults()`, zero-dep Telemetry facade split |
| [Azure Monitor OpenTelemetry sampling](https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-sampling) | Rate-limited `TracesPerSecond` default, trace-based log sampling, Application Insights table mapping and histogram flattening |
| [OpenTelemetry Java](https://opentelemetry.io/docs/languages/java/), [Baggage span processor](https://github.com/open-telemetry/opentelemetry-java-contrib/tree/main/baggage-processor), and [Spring Boot starter](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/) | Java / Spring Boot setup, `@WithSpan`, and baggage-to-span copying |
| [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/), [Go](https://opentelemetry.io/docs/languages/go/), and [Rust](https://opentelemetry.io/docs/languages/rust/) | Language idioms in [assets/other-languages.md](../assets/other-languages.md) |
| [Client-side apps](https://opentelemetry.io/docs/platforms/client-apps/) | Browser, mobile and edge tracing |

## What this skill adds

The two-module facade/wiring split, `UnitOfWork` lifecycle (`success`/`error`/`cancelled`, outliving-task guard, `error.type` preservation on 5xx), narrow three-layer manual tracing rule, per-item linked root spans for batch jobs, privacy-by-design exception hygiene (message-free stack traces with inner-exception chains and origin-only deduping), mechanical schema-drift verification against `docs/observability.md`, the parallel-safe wide-event test harness, the 9-point exit-path diff review checklist, brownfield adoption with shrinking baselines, and the maintenance sweep.

## For the project's conventions doc

Link the three wide-event articles (*Logging Sucks*, *Observability wide events 101*, and *Canonical log lines*) from `docs/observability.md` so contributors can read the reasoning behind the model.
