# PR 2: wide events and schema discipline

Branch: `observability/wide-events`. If PR 1 is still open, branch from it and target PR 1's branch so the diff shows only the wide-event work; otherwise branch from the default branch.

## Who decides what

The wide-event content model is Boris Tane's: one context-rich event per unit of work per service hop, enriched as the work runs, emitted once when it ends. Read [vendor/logging-best-practices/SKILL.md](../vendor/logging-best-practices/SKILL.md) in full. This file adds what that skill does not cover: storing the event on the root span, separating framework outcome from domain outcomes, exception-message privacy, schema-drift enforcement, sampling with one decider, and proving telemetry beside behaviour.

Where an example in `logging-best-practices` logs personal data (such as an email address or raw exception message), the privacy rules below win.

## Step 1: decide where the event lives

**Default: the root span is the event.** PR 1 already gives every unit of work a root span (`SERVER` for HTTP, `CONSUMER` for jobs/batch items/consumers). Writing every field directly to that root span avoids double ingestion billing and eliminates trace/log sampling drift.

**Exception: a logged event beside the root span**, only when the backend is log-first (Loki, ELK, CloudWatch Logs, a log archive) and cannot filter/group by span attributes.

| | Root span is the event (default) | Logged event (exception) |
| --- | --- | --- |
| **Written by** | The root span when it ends; no log line | The single shared logger, in middleware `finally`: **`ERROR` level when `outcome == "error"`, `INFO` otherwise** |
| **`enrich()` writes to** | The root span only (primitive overloads) | Both the event object and the root span (flattened to dotted keys) |
| **Correlation** | W3C `traceparent` + error response `traceId`/`requestId` | `trace_id` and `span_id` on the logged event + `traceparent` |
| **Shape** | Flat dotted `snake_case` keys (`operation.kind`), primitives only | Nested objects allowed on log; flat dotted keys on root span |
| **Watch for** | SDK attribute count limit (128 default; raise `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT` if needed) and backend key/value length limits | Paying for every field twice, trace-based log sampling dropping logs, and ensuring server errors log at `ERROR` (never `INFO`) |

Record the choice and reasoning in `docs/observability.md`.

## Step 2: wire framework lifecycle and domain outcomes

Place the wide-event middleware **ahead** of the framework's exception handler so `finally` observes the final HTTP status code and any handled exception (`IExceptionHandlerFeature` in ASP.NET Core, `c.error` in Hono, etc.).

1. **Framework `outcome`:**
   - `"success"` — normal completion or `2xx`/`3xx`/`4xx` (including exceptions mapped to `4xx` like `404`).
   - `"error"` — `5xx` response or escaped non-cancellation exception. Sets root span status `ERROR` and `error.type`.
   - `"cancelled"` — client aborted the request or host is shutting down (`OperationCanceledException` / `AbortError` / `context.Canceled`) without a `5xx`. Never mark cancellation `ERROR`.
   - **Timeouts are errors, not cancellations:** detect timeout-wrapped cancellations (e.g. .NET `TaskCanceledException { InnerException: TimeoutException }`, Go `context.DeadlineExceeded`, JS `TimeoutError`).
2. **Non-exception `5xx` `error.type` survival:**
   - When a handler returns a `5xx` without throwing (e.g. a BFF returning `502` on a missing or contradictory downstream body), enrich a domain code: `enrich("error.type", "missing_quota")` alongside `downstream.failure = "invalid_response"` and `downstream.status_code`.
   - Ensure the span processor restores that enriched `error.type` in `OnEnd` if server instrumentation overwrites `error.type` with `"500"` / `"502"` / `"503"`.
3. **Domain outcomes on every exit path:**
   - Handlers, ports and jobs enrich bounded `snake_case` literal codes (`operation.outcome`, `target_system.outcome`, `auth.decision`, `auth.denied_reason`, `auth.failure`, `downstream.failure`) on success, refusals (`401`/`403`/`404`/`409`), and failures (`502`/`503`) alike.
   - Map domain types to literal strings via exhaustive switches — never `enum.ToString()` or free-text sentences.
4. **Primitive-only `enrich()` API:**
   - Enforce primitive values (`string`, numeric, `boolean`) at compile time where the language allows so nested objects and accidental `.ToString()` dumps cannot compile.

## Step 3: privacy, exception hygiene & log cleanup

1. **Technical IDs only.** Never put personal data (emails, usernames, names, national IDs, passwords, tokens, auth headers, raw bodies) into attributes, span names, or hand-written error messages.
2. **Authenticate before recording route/scope IDs.** Record `tenant.id` / `org.id` after authentication succeeds and before authorization decides, preventing anonymous probes from injecting PII or unbounded values.
3. **Never export raw `Exception.Message` automatically.**
   - Exception messages commonly include the failing input. Record the exception **type name** and a **message-free stack trace preserving the full inner/cause exception chain** (`---> InnerExceptionType\n...`). Keep span status descriptions empty.
   - On Application Insights, set `exception.message` to the exception type name (never empty `""`, which causes App Insights to drop the exception item).
   - Dedupe exception events across nested spans (`ConditionalWeakTable` / `WeakMap`) so one throw records one exception event at origin and `ERROR` + `error.type` on ancestors.
   - Only attach `error.message` when hand-written with a sanitized, low-cardinality summary.
4. **Replace in-request logs and silence noisy framework loggers.**
   - Inside any unit of work, convert `console.*` / `ILogger` / `logger.info` calls to `enrich()` or delete them. Reserve host logs strictly for startup, shutdown, and host lifecycle outside any unit of work.
   - Filter out framework logs that duplicate span data with raw messages, full URLs, or SQL (`ExceptionHandlerMiddleware`, `Polly`, `System.Net.Http.HttpClient`, `Microsoft.EntityFrameworkCore`, `Npgsql`, or your stack's equivalents).
   - Outside local development, restrict stdout/console logging to host startup/shutdown so crashes before telemetry export still appear in container logs without leaking unredacted request data.
5. **Enforce mechanically.** Ban `Console` / `console.*` / `System.out` / `print` / `fmt.Print*` outside the logger/telemetry module (use a shrinking baseline on brownfield repos per [adopt.md](adopt.md#lint-rules-on-an-existing-codebase)).

## Step 4: schema table & drift check

Document every wide-event field in `docs/observability.md`'s schema table (`Field | Meaning | Always present`) using consistent `snake_case` prefixes:
- Shared prefixes (`actor.*`, `tenant.*` / `org.*`, `auth.*`, `operation.*`, `target_system.*`, `downstream.*`, `error.*`)
- Bounded-context prefixes (`print.*`, `devices.*`, `billing.*`)

Add a fast deterministic test or lint script that extracts every string-literal key passed to `enrich(...)` and `setRequestContext(...)` in production code and fails CI if any key is missing from `docs/observability.md`'s schema table.

## Sampling

**Default: keep every event.** Most systems do not have the volume to justify sampling's complexity and loss of exact counts. Document the rules below in `docs/observability.md` so they are ready when volume or cost calls for them.

**When sampling is needed, tail-sample with one decider** ([Logging Sucks](https://loggingsucks.com/)):

1. **Always keep errors:** every `5xx`, escaped exception, and failed job item.
2. **Always keep slow work:** above a fixed p99 latency threshold recorded in `docs/observability.md`.
3. **Always keep priority/flagged traffic:** VIP/enterprise tenants, test accounts, active feature-flag rollouts.
4. **Randomly keep a small share of the rest:** e.g. 1–5% of healthy, fast traffic.

The service owning the root span decides once at the end (`shouldSample`), writing `sampling.keep` (`bool`) and `sample_rate` (`double`) onto the root span. Services export 100% of spans to an OpenTelemetry Collector whose `tail_sampling` processor keeps every trace with `sampling.keep = true` (`boolean_attribute` policy) plus any trace with a downstream error (`status_code` policy). Never let both the app and Collector make independent random coin flips. Once sampling is on, take availability and traffic counts from OpenTelemetry metrics (or weight by `sample_rate`).

## Prove it works

Assert telemetry **beside behaviour** in feature/integration tests (and in a unit-of-work test helper for non-HTTP adapters/jobs):

1. A successful unit of work produces one wide event with `outcome = "success"`, identity fields, and domain context.
2. A `4xx`-mapped exception leaves `outcome = "success"` while recording the domain refusal code (`401`/`403`/`404`/`409`).
3. A `5xx` (both with an exception and without an exception, e.g. gateway `502`) produces one event with `outcome = "error"`, `ERROR` status, the expected `error.type` preserved past span end, and **zero** raw `Exception.Message` leakage (while preserving inner exception types/stack traces).
4. Client cancellation / host shutdown sets `outcome = "cancelled"` without `ERROR`, while an HTTP timeout sets `outcome = "error"`.
5. If a logged-event backend is used: success logs at `INFO`, error logs at `ERROR`, and the log carries `trace_id` and `span_id`.
6. The schema-drift check passes in CI.

## Done when

- [ ] No stray logging or banned APIs remain (or baseline only shrinks).
- [ ] Schema-drift check runs in CI and passes.
- [ ] Behaviour tests assert key wide-event fields across success, refusal, failure, cancellation, and non-HTTP adapter/job paths.
- [ ] `docs/observability.md` holds where the event lives, the complete schema table, prefixes, privacy rules, SLIs, and sampling decision.
