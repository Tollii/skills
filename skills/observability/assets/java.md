# Java / Spring Boot

Blueprint for Java 17+, Spring Boot 3+, OpenTelemetry Java agent 2.x (or starter), and SLF4J 2. Confirm exact type, property and package names against the versions the project installs.

## Setup paths

Pick one setup path; the facade, middleware and ArchUnit rules below stay the same:

1. **OpenTelemetry Java agent (default):** `java -javaagent:opentelemetry-javaagent.jar -jar app.jar` configured via `OTEL_*` env vars (`OTEL_SERVICE_NAME`, `OTEL_RESOURCE_ATTRIBUTES`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_TRACES_EXPORTER=none` when offline, `OTEL_PROPAGATORS=tracecontext`, `OTEL_TRACES_SAMPLER=parentbased_always_on`). Instruments servlets, HTTP clients, JDBC and messaging with zero setup code.
2. **Community `opentelemetry-spring-boot-starter`:** for GraalVM native images or YAML config.
3. **Spring Boot 4 `spring-boot-starter-opentelemetry`:** Micrometer Observation path; disable default localhost OTLP metrics (`management.otlp.metrics.export.enabled=false`) when no Collector is configured.

## 1. Telemetry facade (`..telemetry..`)

Keep `WideEvent` and `RequestContext` in one small telemetry package using OpenTelemetry `Context` (which the agent propagates across executors and reactive operators, unlike `ThreadLocal`). Typed overloads keep attributes primitive and preserve numeric/boolean types (never `String.valueOf(Object)`):

```java
package com.example.telemetry;

import io.opentelemetry.api.common.AttributeKey;
import io.opentelemetry.api.common.Attributes;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.context.Context;
import io.opentelemetry.context.ContextKey;

import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.Collections;
import java.util.IdentityHashMap;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicBoolean;

public final class UnitOfWork {
    public static final ContextKey<UnitOfWork> KEY = ContextKey.named("app-unit-of-work");
    private static final Set<Throwable> RECORDED = Collections.synchronizedSet(Collections.newSetFromMap(new IdentityHashMap<>()));

    private final Span root;
    private final Map<String, Object> fields = new ConcurrentHashMap<>();
    private final AtomicBoolean ended = new AtomicBoolean(false);

    public UnitOfWork(Span root) { this.root = root; }

    public static Optional<UnitOfWork> current() {
        UnitOfWork unit = Context.current().get(KEY);
        return unit != null && !unit.ended.get() ? Optional.of(unit) : Optional.empty();
    }

    public Span root() { return root; }
    public Map<String, Object> fields() { return fields; }
    public void close() { ended.set(true); }

    public void succeed() { root.setAttribute("outcome", "success"); }
    public void cancel() { root.setAttribute("outcome", "cancelled"); }

    public void fail(Throwable error) {
        root.setAttribute("outcome", "error");
        root.setStatus(StatusCode.ERROR);
        if (error == null) return;

        String errorType = error.getClass().getSimpleName();
        root.setAttribute("error.type", errorType);
        if (RECORDED.add(error)) {
            root.addEvent("exception", Attributes.of(
                AttributeKey.stringKey("exception.type"), errorType,
                // Non-empty for Application Insights; never export raw Throwable.getMessage().
                AttributeKey.stringKey("exception.message"), errorType,
                AttributeKey.stringKey("exception.stacktrace"), stackWithoutMessages(error)));
        }
    }

    private static String stackWithoutMessages(Throwable error) {
        var sb = new StringBuilder();
        for (Throwable cur = error; cur != null; cur = cur.getCause()) {
            if (!sb.isEmpty()) sb.append("\n ---> ");
            sb.append(cur.getClass().getName());
            for (StackTraceElement frame : cur.getStackTrace()) {
                sb.append("\n\tat ").append(frame);
            }
        }
        return sb.toString();
    }
}

public final class WideEvent {
    public static void enrich(String key, String value) {
        if (value != null) UnitOfWork.current().ifPresent(u -> u.root().setAttribute(key, value));
    }
    public static void enrich(String key, long value) {
        UnitOfWork.current().ifPresent(u -> u.root().setAttribute(key, value));
    }
    public static void enrich(String key, double value) {
        UnitOfWork.current().ifPresent(u -> u.root().setAttribute(key, value));
    }
    public static void enrich(String key, boolean value) {
        UnitOfWork.current().ifPresent(u -> u.root().setAttribute(key, value));
    }
}

public final class RequestContext {
    public static void set(String key, String value) {
        if (value == null) return;
        UnitOfWork.current().ifPresent(u -> {
            u.fields().put(key, value);
            u.root().setAttribute(key, value);
            Span active = Span.current();
            if (active != u.root()) active.setAttribute(key, value);
        });
    }
}
```

### Narrow manual spans (`@WithSpan`) and batch-item linked roots

- **Do not annotate every `@Service` method.** The Java agent already spans HTTP requests, JDBC, HTTP clients and messaging. Use `@WithSpan` (`opentelemetry-instrumentation-annotations`) **only** on non-HTTP roots (scheduled jobs, listeners with `SpanKind.CONSUMER`), uninstrumented I/O, and slow sub-steps worth their own waterfall bar.
- **Per-item linked roots for batch jobs:** start each item from `Context.root()` with `.setSpanKind(SpanKind.CONSUMER).addLink(tickSpan.getSpanContext())` inside a fresh `UnitOfWork` (in the telemetry package, the sole owner of `Tracer`), so items never inherit or overwrite each other's fields.

## 2. Request context propagation & wide-event filter

To copy request-identity fields onto every child span under the Java agent, enable local-only baggage copying (keeping `OTEL_PROPAGATORS=tracecontext` so baggage never leaves the process):

```sh
OTEL_JAVA_EXPERIMENTAL_SPAN_ATTRIBUTES_COPY_FROM_BAGGAGE_INCLUDE=request.id,actor.id,tenant.id
OTEL_PROPAGATORS=tracecontext
```

Place `RequestContextFilter` **after** Spring Security authentication (so `actor.id` and `tenant.id` are never recorded for unauthenticated `401` probes, while `403` refusals still carry `tenant.id`).

Place `WideEventFilter` at highest precedence (after the starter's server-span filter if using a starter). In the default root-span-as-event mode, every lifecycle attribute goes directly onto `root` — no duplicate log line:

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class WideEventFilter extends OncePerRequestFilter {
    public static final String HANDLED_ERROR_ATTR = "app.handled_error";

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        Span root = Span.current();
        UnitOfWork unit = new UnitOfWork(root);
        Throwable escaped = null;

        try (Scope ignored = Context.current().with(UnitOfWork.KEY, unit).makeCurrent()) {
            RequestContext.set("request.id", req.getRequestId());
            chain.doFilter(req, res);
        } catch (Throwable t) {
            escaped = t;
            throw t;
        } finally {
            Throwable err = escaped != null ? escaped : (Throwable) req.getAttribute(HANDLED_ERROR_ATTR);
            int status = escaped != null && !res.isCommitted() ? 500 : res.getStatus();
            boolean isServerError = status >= 500;

            if (escaped != null || isServerError) {
                unit.fail(err);
            } else {
                unit.succeed();
            }
            unit.close();
        }
    }
}
```

In your `@ControllerAdvice`, stash handled exceptions on `req.setAttribute(WideEventFilter.HANDLED_ERROR_ATTR, ex)` so exceptions mapped to `4xx` stay `outcome = "success"`, while `5xx` ones record `error.type` without leaking `ex.getMessage()`. For async dispatches (`req.isAsyncStarted()`), finish the `UnitOfWork` in `AsyncListener.onComplete` instead of `finally`.

**Logged-event exception (log-first backends only):** if emitting a JSON log line beside the root span, choose `log.atError()` when `escaped != null || isServerError` and `log.atInfo()` otherwise — **never** log `5xx` or escaped exceptions at `INFO`:

```java
var entry = (escaped != null || isServerError) ? log.atError() : log.atInfo();
eventFields.forEach(entry::addKeyValue);
entry.log("request");
```

## 3. Enforcement & tests

ArchUnit rules run with the normal test suite:

```java
@AnalyzeClasses(packages = "com.example")
class ObservabilityRules {
    @ArchTest
    static final ArchRule only_telemetry_opens_spans =
        noClasses().that().resideOutsideOfPackage("..telemetry..")
            .should().dependOnClassesThat().haveFullyQualifiedName("io.opentelemetry.api.trace.Tracer");

    @ArchTest
    static final ArchRule no_standard_streams = GeneralCodingRules.NO_CLASSES_SHOULD_ACCESS_STANDARD_STREAMS;
}
```

Add a fast test scanning `src/main/java` for string-literal keys passed to `WideEvent.enrich(...)` / `RequestContext.set(...)` and asserting every key appears in `docs/observability.md`'s schema table. Use `opentelemetry-sdk-testing` (`InMemorySpanExporter` / `OpenTelemetryExtension`) with per-request random `traceparent` headers to prove tracing and wide-event behaviour in parallel feature tests.
