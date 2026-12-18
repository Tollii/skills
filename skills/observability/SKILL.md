---
name: observability
description: "OpenTelemetry tracing and root-span wide events for any codebase, new or existing, across servers, background jobs, browsers, mobile apps and edge workers. Use to bootstrap observability from scratch, adopt an existing setup, add or change spans, wide-event fields or logs, review a diff's telemetry across every exit path, or run a periodic maintenance sweep."
license: MIT
---

# Observability

Any request, job or batch item must be explainable after the fact from two things: its OpenTelemetry trace, and one **wide event** per unit of work (by default, the root span itself) in place of scattered log lines.

There are no duplicate metrics to keep in step. Counts, rates and latencies come from querying wide events and spans. Add OpenTelemetry metrics only for state no unit of work carries (queue depth, connection pools, runtime memory), for dashboards that already depend on them, or for request and error counts once sampling is enabled.

The wide-event content model is Boris Tane's `logging-best-practices` skill, embedded verbatim in [vendor/logging-best-practices](vendor/logging-best-practices/SKILL.md). This skill supplies the portable OpenTelemetry architecture, the unit-of-work primitives, privacy and schema discipline, enforcement, and review procedures.

## Files in this skill

Read only what the current mode and language need.

| File | Read it when |
| --- | --- |
| [references/architecture.md](references/architecture.md) | Bootstrapping a new project or recreating the facade, unit-of-work, batch-item, privacy, and guardrail architecture in any language |
| [references/backend.md](references/backend.md) | Choosing a backend, configuring OTLP or Azure Monitor / Application Insights, or tracing browser, mobile and edge clients |
| [references/tracing.md](references/tracing.md) | Building or fixing tracing and units of work (PR 1), including narrow traced layers and sampling |
| [references/wide-events.md](references/wide-events.md) | Building or fixing wide events (PR 2): outcome vs domain outcome, exception hygiene, schema-drift enforcement, and sampling |
| [vendor/logging-best-practices](vendor/logging-best-practices/SKILL.md) | Judging what business context an event should contain. Boris Tane's skill, verbatim; when the root span is the event, its logger, JSON and log-level rules have nothing to act on |
| [references/review.md](references/review.md) | Reviewing a diff's telemetry across every exit path |
| [references/adopt.md](references/adopt.md) | Bringing existing tracing or logging up to standard with shrinking baselines |
| [references/maintenance.md](references/maintenance.md) | Running a periodic sweep over changes since `Last swept` |
| [references/sources.md](references/sources.md) | Someone asks why a rule exists |
| [assets/dotnet.md](assets/dotnet.md) | Implementing in C# / ASP.NET Core / .NET Aspire |
| [assets/typescript.md](assets/typescript.md) | Implementing in TypeScript / Node / Bun / Deno |
| [assets/java.md](assets/java.md) | Implementing in Java / Spring Boot |
| [assets/other-languages.md](assets/other-languages.md) | Implementing in Python, Go or Rust |
| [assets/conventions-doc.md](assets/conventions-doc.md) | Creating or extending the project's `docs/observability.md` |
| [scripts/survey.sh](scripts/survey.sh) | Step 1 of setup, adoption or maintenance to collect mechanical facts |

Assets are blueprints to adapt to the project's framework and naming, never files to copy blindly.

## Step 1: find out where the project stands

Read before deciding anything. Run `bash <this skill's folder>/scripts/survey.sh` from the repository root for mechanical facts (telemetry packages, `console.*` / stdout counts, direct span calls, earlier runs), then read the code for:

- **Stack:** languages, runtimes, web framework, background/queue workers, monorepo layout (deployed hosts vs shared domain libraries vs clients).
- **Units of work:** HTTP routes, scheduled/batch jobs, queue consumers, webhooks, startup migrations, CLI commands, and client page loads / actions.
- **Existing telemetry:** OpenTelemetry packages, vendor SDKs/agents, loggers, and env vars or infra config naming a backend.
- **Identity:** how actors/users, tenants/orgs, and main domain entities are identified, and where each becomes known.
- **Earlier runs:** a conventions doc (`docs/observability.md` by default) and any `observability/*` branches or PRs. Decisions recorded in the conventions doc stand unless they no longer fit the code.

For a narrow change or diff review, read the project's `docs/observability.md` and the changed code; skip the full survey.

## Step 2: pick the mode

| Situation or request | Mode |
| --- | --- |
| A single change: trace a boundary, add a field, fix a log call | **Narrow change.** Follow `docs/observability.md` and the universal rules below; update the schema table in the same commit. Open no extra PRs. If no setup exists yet, say so and offer a bootstrap or adoption. |
| Review a branch or diff's telemetry | **Diff review:** [references/review.md](references/review.md). Walk every changed endpoint, handler, port, adapter and job across every exit path. |
| No tracing, no logging worth keeping | **Bootstrap (full setup):** read [references/architecture.md](references/architecture.md), then run steps 3–6 below. |
| Existing tracing or logging not built by this skill | **Adopt:** [references/adopt.md](references/adopt.md). |
| Tracing exists and follows this skill, no wide events yet | Resume at step 5. |
| Both halves exist and follow this skill | **Maintenance pass:** [references/maintenance.md](references/maintenance.md). |

Judge by the code, not the doc alone. A conventions doc with no working telemetry facade behind it means setup was never finished.

## Full setup (bootstrap)

### Step 3: decide where telemetry goes

Follow [references/backend.md](references/backend.md). Keep application code vendor-neutral (OpenTelemetry SDK, OTLP exporter, standard `OTEL_*` env vars). An existing backend wins; otherwise ask one question with a recommendation, or default to plain OTLP and state so at the top of PR 1.

### Step 4: PR 1, tracing and unit of work

Branch `observability/tracing` from the default branch. Follow [references/architecture.md](references/architecture.md) and [references/tracing.md](references/tracing.md):

1. Split a zero-dependency telemetry facade (`enrich`, `setRequestContext`, `traced`) from the service/SDK wiring module so domain libraries never pull in exporters or web frameworks.
2. Wire SDK setup, W3C `traceparent` propagation, request-scoped `UnitOfWork`, non-HTTP root spans (`CONSUMER` kind), linked per-item roots for batch jobs, and sampling config.
3. Add mechanical guardrails banning raw tracer/console APIs outside the telemetry module and checking that every executable host wires telemetry.
4. Prove it with parallel-safe, in-memory exporter tests.

### Step 5: PR 2, wide events and schema discipline

Branch `observability/wide-events` (from PR 1 if still open, otherwise from the default branch). Follow [references/wide-events.md](references/wide-events.md):

1. Use the root span as the wide event by default (a logged event beside it only for log-first backends, using `ERROR` level for failures and `INFO` for successes).
2. Add framework `outcome` (`success` / `error` / `cancelled`), domain `error.type` survival on 5xx, exception-message hygiene (types + inner stack traces, no raw messages), and framework log filters suppressing duplicate SQL/HTTP/exception logs.
3. Replace scattered in-request logs with `enrich()` calls using flat dotted `snake_case` keys and primitive values.
4. Add a schema-drift check verifying emitted literal keys against `docs/observability.md`'s schema table, and prove wide-event behaviour in feature tests.

### Step 6: the conventions doc

Create `docs/observability.md` from [assets/conventions-doc.md](assets/conventions-doc.md) in PR 1 and extend it in PR 2. Keep it short, truthful, and updated in the same commit whenever a field, traced layer, or decision changes.

## Rules that hold in every mode

- **One event per unit of work.** Handlers, ports and jobs enrich the active unit of work's wide event (`enrich` / `setRequestContext`); they write no scattered log lines. Reserve host logs for startup, shutdown and lifecycle events outside any unit of work.
- **Enriching needs no manual span.** Every traced HTTP request already has a root span and unit of work. Put manual spans (`traced` / `Traced.RunAsync` / `@WithSpan`) at the function definition in **three places only**: non-HTTP roots (jobs, consumers, startup tasks), uninstrumented I/O, and slow or independently failing sub-steps. Leave instrumented I/O (HTTP clients, DB drivers) and ordinary handlers or pure domain logic unspanned.
- **One root wide event per batch item.** Inside a periodic job or queue batch, each item runs in its own unparented `CONSUMER` root span linked to the tick or producer span, with the outer unit of work detached before starting the span so items never overwrite or inherit each other's fields.
- **Framework owns `outcome`; domain owns domain outcomes.** The framework sets `outcome` (`success`, `error`, `cancelled`), error status and exception `error.type`. Domain code records bounded literal codes (`operation.outcome`, `target_system.outcome`, `auth.decision`, `downstream.failure`) on every exit path, including early returns (`401`, `403`, `404`, `409`, `503`) and non-exception `5xx` responses (`error.type`).
- **Technical IDs only; no raw exception messages.** Keep PII, secrets, bodies, usernames, emails and raw `Exception.Message` out of attributes, span names and exception events. Set tenant/scope IDs only after authentication and before authorization.
- **Schema table is the source of truth.** Document every field (name, bounded values, presence) in `docs/observability.md` no later than the commit that first sets it, and enforce it mechanically against drift.
- **Tests are the proof.** Assert important telemetry fields beside behaviour using an in-memory span harness — never only on a clean build, and never in brittle telemetry-only unit tests.
- **Vendor-neutral and safe offline.** Changing backend is a config change. With no endpoint configured, the app still runs and spans still record for tests.

## Pull requests and final report

Follow the repository's branch, commit and PR conventions. Never push to the default branch. Each PR description states what was added, how it was verified, required env vars/secrets, and anything skipped with reason.

End every bootstrap, adoption or maintenance run with:
- PR links (or local branches if unable to push).
- Backend decision (found, chosen, or defaulted) and where the event lives.
- Sampling decision and env vars required before telemetry flows.
- Any gaps or items needing human judgment.

## Credit

The wide-event content model is Boris Tane's `logging-best-practices` skill ([Logging Sucks](https://loggingsucks.com/)), embedded verbatim in `vendor/logging-best-practices`. See [references/sources.md](references/sources.md) and `LICENSE`.
