# Maintenance pass

Run when both tracing and wide events exist and follow this skill. Read `docs/observability.md` first — its decisions stand unless they no longer fit the code.

## Where the sweep starts

Take the first date that exists:

1. The `Last swept` date at the top of `docs/observability.md`.
2. The merge date of the last `observability/*` PR.
3. The date the telemetry facade was first added:
   ```sh
   git log --diff-filter=A --format=%cs -- <telemetry facade> | tail -1
   ```

Never start from the date the helpers or lint rules were last edited — unrelated edits would skip code written earlier. Run `bash <skill-dir>/scripts/survey.sh <date>` on the default branch to list source files changed since that date.

## The pass

1. **Run every mechanical check:** build, banned-API analyzers/linters, architecture boundary tests, and the schema-drift check against `docs/observability.md`.
2. **Walk every changed file with the [review checklist](review.md).** Read the files; do not rely on lint alone. Whenever you find a gap a mechanical check should have caught (a span opened through a new API, a console write through an unbanned wrapper, an undocumented literal key), tighten the guardrail as well as fixing the code.
3. **Check system-wide drift beyond the changed files:**
   - New kinds of work (a new background job, queue consumer, startup migration, webhook or CLI) open their own `CONSUMER` root unit of work (and linked per-item roots for batches).
   - New outgoing calls carry W3C `traceparent` (clients as well as servers) and never leak secrets/PII in URLs or headers.
   - New I/O sits cleanly in the documented traced layers (instrumented I/O not double-traced; uninstrumented I/O spanned at the definition).
   - New framework or database/HTTP libraries are not spamming duplicate span/SQL/exception-message logs through the log exporter.
   - `Deliberately left out` items still match reality (e.g. frontend still uninstrumented, no queue yet, sampling still off).
   - Any brownfield lint baseline has only shrunk.
   - The sampling decision and SLI queries still fit current volume, cost and backend behaviour.
   - Telemetry packages and exporters are current and not deprecated.
4. **Fix in small commits**, keeping code, tests and `docs/observability.md` in sync in the same commit. Update `Last swept` to today in the final commit (keep the tracing vs wide-event PR split if opening separate PRs).
5. **If everything holds,** update only `Last swept` (or open nothing if no doc change is needed) and report what was checked.

## What the report says

- Start date used and number of files walked.
- Each finding (`file:line`, exit path, blind spot) and whether the fix touched code, `docs/observability.md`, tests, or a guardrail.
- Anything left for the owner's judgment (sampling thresholds, opt-outs, newly eligible `Deliberately left out` items).
