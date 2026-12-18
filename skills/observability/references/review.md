# Diff review checklist

Use when reviewing a branch, PR or work-in-progress diff's observability. Read the project's `docs/observability.md` first — its decisions and schema table are the source of truth.

List every changed production file (`git diff <base>...HEAD -- <src paths>`). For **each** changed endpoint, handler, middleware, port, adapter and background job, walk **every exit path** (success, every `401`/`403`/`404`/`409` refusal, every `502`/`503` downstream failure, cancellation, timeout, skipped/superseded job state) through all nine checks:

1. **Unit of work.** Every traced HTTP request runs inside one; every background job, reconciliation loop, startup migration or queue consumer runs inside a root `CONSUMER` span; every batch job uses one unparented linked root per item so items never overwrite or inherit each other's fields.
2. **Identity & ordering.** Request-identity fields (`actor.id`, `tenant.id` / `org.id`) and entity IDs are set as soon as known (`setRequestContext` for fields that belong on child spans, `enrich` for event-only fields). Tenant/scope IDs are set **after** authentication and **before** authorization — so `403` carries the scope and anonymous `401` probes never inject unvalidated route values.
3. **Domain outcome.** Every exit path records the domain outcome codes documented in `docs/observability.md` (`operation.outcome`, `target_system.outcome`, `auth.decision` / `auth.denied_reason`, `downstream.failure`, etc.), including early returns that never reach a downstream service. Gateways/BFFs pass on what the downstream service reported, and sibling adapters (e.g. two external providers) record failures consistently.
4. **External / target system calls.** Each call is covered by official instrumentation or a single manual `CLIENT` span at the adapter definition (never double-traced). It records `target_system.name`, method, attempts (proving writes aren't retried), and `target_system.failure` on failure, with no secrets, tokens, query-string PII or bodies in URLs or attributes.
5. **Failures & cancellation.** Any `5xx` returned without an exception (such as a gateway `502` on a missing or contradictory downstream body) enriches a domain `error.type` (and `downstream.status_code`) that survives span end. No exception is swallowed to hide a failure; no raw `Exception.Message` leaks into attributes, status descriptions or logs; client aborts / shutdowns record `outcome = "cancelled"`, while timeouts count as failures.
6. **Cardinality & privacy.** Bounded `snake_case` literal string codes (never `enum.ToString()` or free-text sentences); technical IDs only (no emails, usernames, national IDs, secrets or raw payloads); low-cardinality span names with IDs in attributes only.
7. **Logging.** No stray `ILogger`, `console.*`, `print` or ad-hoc logger calls inside a unit of work. No newly added framework or DB/HTTP client logger spamming spans/SQL/URLs/messages to the log exporter.
8. **Drift.** Every key, allowed value set, and "Always present" condition set in the diff matches `docs/observability.md`'s schema table — and every schema row the diff touches still matches the code (including skipped/superseded/early-return branches). Run any automated schema-drift test.
9. **Tests.** Important fields, outcome codes and non-exception `5xx` `error.type` codes are asserted beside behaviour through the project's wide-event test harness (not in brittle telemetry-only tests). Adapter and job tests execute inside a unit of work so `enrich()` calls are actually captured and proven.

## Report format

For each finding, report:
- **Location:** `file:line`
- **Checklist item:** `#1`–`#9`
- **Exit path:** the concrete input/state path affected (e.g. `404 not_member`, `502 missing body`, `throttled after retries`, `superseded sync`)
- **Blind spot / defect:** what is missing, wrong or leaking in telemetry
- **Fix:** whether to change code, `docs/observability.md`, a guardrail, tests, or more than one

Done only when every changed endpoint, handler, port, adapter and job has been walked across all nine items.
