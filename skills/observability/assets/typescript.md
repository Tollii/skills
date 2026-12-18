# TypeScript / Node / Bun / Deno

Blueprint for TypeScript services using `@opentelemetry/api` and `@opentelemetry/sdk-trace` (or `@opentelemetry/sdk-trace-base` on older majors — install whichever matches `@opentelemetry/api`, never both). Confirm imports and constructor options against the versions the project installs.

## Module split

```text
src/telemetry/
├── index.ts             # zero-exporter facade: enrich, setRequestContext, traced, runLinkedRoot, runServerSpan, tracedFetch
├── sdk.ts               # SDK setup, resource attributes, RequestContextProcessor, OTLP exporter
└── instrumentation.ts   # loaded first (node --import ./src/telemetry/instrumentation.ts) + graceful shutdown
```

Domain modules import **only** from `src/telemetry/index.ts`. Only the service entry point loads `instrumentation.ts`.

## 1. Telemetry facade (`src/telemetry/index.ts`)

Uses `AsyncLocalStorage` for `UnitOfWork` so `enrich()` and `setRequestContext()` work anywhere in the call chain without threading a framework context object through domain code:

```ts
import { AsyncLocalStorage } from "node:async_hooks";
import {
  context,
  propagation,
  ROOT_CONTEXT,
  SpanKind,
  SpanStatusCode,
  trace,
} from "@opentelemetry/api";
import type { Context, Link, Span } from "@opentelemetry/api";
import type { ReadableSpan, Span as SdkSpan, SpanProcessor } from "@opentelemetry/sdk-trace";

const tracer = trace.getTracer("app");
const recordedExceptions = new WeakSet<object>();

export type Primitive = string | number | boolean;

type UnitOfWork = {
  root: Span;
  fields: Record<string, Primitive>;
  ended: boolean;
};

const currentUnit = new AsyncLocalStorage<UnitOfWork | undefined>();

function activeUnit(): UnitOfWork | undefined {
  const unit = currentUnit.getStore();
  return unit && !unit.ended ? unit : undefined;
}

/** Add flat, primitive business context to the current unit of work's root span. */
export function enrich(key: string, value: Primitive | null | undefined): void {
  if (value === null || value === undefined) return;
  activeUnit()?.root.setAttribute(key, value);
}

/** Set request-identity fields on the root span, active span, and every future child span. */
export function setRequestContext(key: string, value: Primitive | null | undefined): void {
  if (value === null || value === undefined) return;
  const unit = activeUnit();
  if (!unit) return;
  unit.fields[key] = value;
  unit.root.setAttribute(key, value);
  const active = trace.getActiveSpan();
  if (active && active !== unit.root) active.setAttribute(key, value);
}

/** Distinguish client/shutdown cancellation from timeouts (which are failures). */
export function isCancellation(err: unknown): boolean {
  return err instanceof Error && err.name === "AbortError";
}

/** Record exception type and message-free stack/cause chain once at origin. */
export function recordSafeException(span: Span, err: unknown): void {
  const errorType = err instanceof Error ? err.constructor.name : typeof err;
  span.setStatus({ code: SpanStatusCode.ERROR });
  span.setAttribute("error.type", errorType);

  if (err && typeof err === "object" && !recordedExceptions.has(err)) {
    recordedExceptions.add(err);
    span.addEvent("exception", {
      "exception.type": errorType,
      // Non-empty for backends like Application Insights that drop empty exception messages.
      "exception.message": errorType,
      "exception.stacktrace": stackWithoutMessages(err),
    });
  }
}

function stackWithoutMessages(err: unknown): string {
  const parts: string[] = [];
  let cur: unknown = err;
  while (cur instanceof Error) {
    const frames = (cur.stack ?? "").split("\n").slice(1).join("\n");
    parts.push(`${cur.constructor.name}${frames ? `\n${frames}` : ""}`);
    cur = (cur as Error & { cause?: unknown }).cause;
  }
  return parts.join("\n ---> ");
}

/**
 * Wrap a function at its definition ONLY for:
 * 1) non-HTTP roots (jobs, consumers, startup tasks — opens a CONSUMER unit of work),
 * 2) uninstrumented I/O, or
 * 3) slow / independently failing sub-steps.
 */
export function traced<A extends unknown[], R>(
  name: string,
  fn: (...args: A) => Promise<R>,
  kind?: SpanKind,
): (...args: A) => Promise<R> {
  return (...args) => {
    const isRoot = !activeUnit();
    const resolvedKind = kind ?? (isRoot ? SpanKind.CONSUMER : SpanKind.INTERNAL);
    return tracer.startActiveSpan(name, { kind: resolvedKind }, async (span) => {
      const execute = async (): Promise<R> => {
        try {
          const result = await fn(...args);
          if (isRoot) span.setAttribute("outcome", "success");
          return result;
        } catch (err) {
          if (isCancellation(err)) {
            if (isRoot) span.setAttribute("outcome", "cancelled");
          } else {
            if (isRoot) span.setAttribute("outcome", "error");
            recordSafeException(span, err);
          }
          throw err;
        } finally {
          span.end();
        }
      };

      if (!isRoot) return execute();

      const unit: UnitOfWork = { root: span, fields: {}, ended: false };
      return currentUnit.run(unit, async () => {
        try {
          return await execute();
        } finally {
          unit.ended = true;
        }
      });
    });
  };
}

/**
 * Run one batch item or consumed message as an unparented CONSUMER root span linked to
 * the tick or producer span, with zero RequestContext inherited from the outer unit.
 */
export function runLinkedRoot<R>(
  name: string,
  run: () => Promise<R>,
  extraLinks: Link[] = [],
): Promise<R> {
  const outerRoot = activeUnit()?.root;
  const links: Link[] = outerRoot ? [{ context: outerRoot.spanContext() }, ...extraLinks] : extraLinks;

  // Detach outer unit BEFORE starting the span so RequestContextProcessor copies nothing from it.
  return currentUnit.run(undefined, () =>
    tracer.startActiveSpan(name, { kind: SpanKind.CONSUMER, links }, ROOT_CONTEXT, (span) => {
      const unit: UnitOfWork = { root: span, fields: {}, ended: false };
      return currentUnit.run(unit, async () => {
        try {
          const result = await run();
          span.setAttribute("outcome", "success");
          return result;
        } catch (err) {
          if (isCancellation(err)) {
            span.setAttribute("outcome", "cancelled");
          } else {
            span.setAttribute("outcome", "error");
            recordSafeException(span, err);
          }
          throw err;
        } finally {
          unit.ended = true;
          span.end();
        }
      });
    }),
  );
}

/**
 * HTTP root middleware helper: extracts W3C traceparent, opens a UnitOfWork, and closes it
 * using the final HTTP status code (handling framework-swallowed exceptions too).
 */
export async function runServerSpan<R>(
  options: {
    name: string;
    headers: Headers;
    requestId: string;
    getStatus: () => number;
    getHandledError?: () => unknown;
    isAborted?: () => boolean;
  },
  run: () => Promise<R>,
): Promise<R> {
  const carrier: Record<string, string> = {};
  options.headers.forEach((value, key) => { carrier[key] = value; });
  const parent = propagation.extract(context.active(), carrier);

  return tracer.startActiveSpan(options.name, { kind: SpanKind.SERVER }, parent, (span) => {
    const unit: UnitOfWork = { root: span, fields: {}, ended: false };
    return currentUnit.run(unit, async () => {
      setRequestContext("request.id", options.requestId);
      let escaped: unknown;
      try {
        return await run();
      } catch (err) {
        escaped = err;
        throw err;
      } finally {
        const status = escaped ? 500 : options.getStatus();
        const err = escaped ?? options.getHandledError?.();
        const isServerError = status >= 500;
        const aborted = Boolean(options.isAborted?.()) && !isServerError && (!err || isCancellation(err));

        if (aborted) {
          span.setAttribute("outcome", "cancelled");
        } else if (escaped || isServerError) {
          span.setAttribute("outcome", "error");
          if (err) recordSafeException(span, err);
          else span.setStatus({ code: SpanStatusCode.ERROR });
        } else {
          span.setAttribute("outcome", "success");
        }

        unit.ended = true;
        span.end();
      }
    });
  });
}

/** Outgoing HTTP call with W3C traceparent injection and query-stripped URL. */
export async function tracedFetch(url: string, init: RequestInit = {}): Promise<Response> {
  const method = init.method ?? "GET";
  const target = new URL(url);
  return tracer.startActiveSpan(
    `HTTP ${method}`,
    {
      kind: SpanKind.CLIENT,
      attributes: {
        "http.request.method": method,
        "server.address": target.hostname,
        "url.full": `${target.origin}${target.pathname}`,
      },
    },
    async (span) => {
      try {
        const carrier: Record<string, string> = {};
        propagation.inject(context.active(), carrier);
        const headers = new Headers(init.headers);
        for (const [k, v] of Object.entries(carrier)) headers.set(k, v);
        const res = await fetch(url, { ...init, headers });
        span.setAttribute("http.response.status_code", res.status);
        if (res.status >= 500) span.setStatus({ code: SpanStatusCode.ERROR });
        return res;
      } catch (err) {
        recordSafeException(span, err);
        throw err;
      } finally {
        span.end();
      }
    },
  );
}

/** Copies active UnitOfWork request-context fields onto every child span at start. */
export class RequestContextProcessor implements SpanProcessor {
  onStart(span: SdkSpan, _parent: Context): void {
    const unit = activeUnit();
    if (unit) span.setAttributes(unit.fields);
  }
  onEnd(_span: ReadableSpan): void {}
  shutdown(): Promise<void> { return Promise.resolve(); }
  forceFlush(): Promise<void> { return Promise.resolve(); }
}
```

**Logged-event exception (log-first backends only):** if the project writes a JSON wide-event log beside the root span, track event fields on `UnitOfWork` and emit with `logger.error(event)` when `outcome === "error"` and `logger.info(event)` otherwise — never `logger.info` for server errors.

## 2. SDK setup (`src/telemetry/sdk.ts` & `instrumentation.ts`)

```ts
// src/telemetry/sdk.ts
import { context, propagation, trace } from "@opentelemetry/api";
import { AsyncLocalStorageContextManager } from "@opentelemetry/context-async-hooks";
import { W3CTraceContextPropagator } from "@opentelemetry/core";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { defaultResource, detectResources, envDetector, resourceFromAttributes } from "@opentelemetry/resources";
import { BatchSpanProcessor, ConsoleSpanExporter, SimpleSpanProcessor, TracerProvider } from "@opentelemetry/sdk-trace";
import type { SpanProcessor } from "@opentelemetry/sdk-trace";
import { RequestContextProcessor } from "./index";

export function startTelemetry(): { shutdown: () => Promise<void> } {
  if (process.env.OTEL_SDK_DISABLED === "true") return { shutdown: async () => {} };

  context.setGlobalContextManager(new AsyncLocalStorageContextManager().enable());
  propagation.setGlobalPropagator(new W3CTraceContextPropagator()); // tracecontext only, no baggage

  const resource = defaultResource()
    .merge(resourceFromAttributes({
      "service.name": process.env.OTEL_SERVICE_NAME ?? "app",
      "service.version": process.env.SERVICE_VERSION ?? process.env.npm_package_version ?? "unknown",
      "vcs.ref.head.revision": process.env.COMMIT_SHA ?? "unknown",
      "deployment.environment.name": process.env.NODE_ENV ?? "development",
      ...(process.env.CLOUD_REGION ? { "cloud.region": process.env.CLOUD_REGION } : {}),
    }))
    .merge(detectResources({ detectors: [envDetector] }));

  const processors: SpanProcessor[] = [new RequestContextProcessor()];
  if (process.env.OTEL_EXPORTER_OTLP_ENDPOINT || process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT) {
    processors.push(new BatchSpanProcessor({ exporter: new OTLPTraceExporter() }));
  } else if (process.env.NODE_ENV !== "production") {
    processors.push(new SimpleSpanProcessor({ exporter: new ConsoleSpanExporter() }));
  }

  const provider = new TracerProvider({ resource, spanProcessors: processors });
  trace.setGlobalTracerProvider(provider);
  return { shutdown: () => provider.shutdown() };
}
```

```ts
// src/telemetry/instrumentation.ts — load via: node --import ./src/telemetry/instrumentation.ts
import { startTelemetry } from "./sdk";

const telemetry = startTelemetry();
for (const signal of ["SIGTERM", "SIGINT"] as const) {
  process.once(signal, () => void telemetry.shutdown().finally(() => process.kill(process.pid, signal)));
}
```

## 3. Enforcement & tests

- **Linter (ESLint / Biome):** ban `console.*` (`no-console`) and restrict imports of `@opentelemetry/api` / `@opentelemetry/sdk-trace` to `src/telemetry/**`.
- **Schema-drift test:** extract every string-literal key passed to `enrich(...)` and `setRequestContext(...)` under `src/` and assert it appears in `docs/observability.md`'s schema table.
- **Parallel-safe tests:** register `InMemorySpanExporter` with `SimpleSpanProcessor`, send each HTTP test request with a fresh random `traceparent` (`00-<traceId>-<parentSpanId>-01`), and look up the completed `SERVER` span by `parentSpanId`. Wrap non-HTTP adapter/job tests in `traced(...)` or `runLinkedRoot(...)` so `enrich()` fields are captured.
