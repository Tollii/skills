# Adopting existing observability

Use when the repository already has tracing or logging not built by this skill: a vendor agent, an APM SDK, inline spans, scattered log lines, or a partial OpenTelemetry setup. Reach the target architecture in [architecture.md](architecture.md) in reviewable steps — keep what works, replace the rest incrementally.

## 1. Inventory before judging

From `scripts/survey.sh` and reading the code, record:

- **Where telemetry goes now,** and who depends on it: dashboards, alerts, on-call runbooks, saved queries. Renaming fields or spans silently breaks them.
- **What produces it:** auto-instrumentation, vendor agent/SDK, inline spans, logger libraries, stdout calls.
- **Volume of debt:** inline span counts and stray log/console counts per package or service.
- **What already matches the target** and needs no change.

## 2. Document current truth + gaps

Create `docs/observability.md` from [assets/conventions-doc.md](../assets/conventions-doc.md) describing the current setup truthfully, and add a **Gaps** section listing each difference from [architecture.md](architecture.md) with the plan to close it. This becomes the normal conventions doc as gaps close.

## 3. Ask before replacing anything people depend on

Keep the existing backend, logger library and vendor agent unless they block the target. Ask, with a recommendation, before:

- **Replacing a vendor SDK/agent with OpenTelemetry.** Most APM vendors accept OTLP, so keeping the backend while switching to OTel is usually low-risk; run side by side briefly if dashboards depend on vendor span names.
- **Changing the logger library** (if using a logged-event backend).
- **Renaming fields or spans** that existing alerts or dashboards query. List every breakage in the PR.

## 4. Close the gaps in the usual split

Keep the two-half split (`observability/tracing` then `observability/wide-events`), splitting further by service or package on large codebases. Keep each converted service/package complete — never half-converted:

- **Tracing & units of work:** introduce the zero-dependency telemetry facade and service wiring, replace inline spans with definition-level spans on the three narrow traced layers, add request context + propagation + batch-item linked roots, and decide sampling.
- **Wide events & privacy:** wire the wide-event middleware ahead of exception handlers, suppress noisy duplicate framework logs, stop exporting raw `Exception.Message`, convert in-request logs to `enrich()` package by package starting with the busiest paths, and add the schema-drift check.

## Lint rules on an existing codebase

A rule reporting hundreds of existing violations on day one blocks adoption or gets disabled. Land it with a **shrinking baseline**:

1. Add the lint/analyzer/test rule as written in [tracing.md](tracing.md#6-mechanical-guardrails) and [wide-events.md](wide-events.md#step-3-privacy-exception-hygiene--log-cleanup).
2. Capture existing violations in a committed baseline file (ESLint suppressions, ArchUnit `FreezingArchRule`, or a `.baseline` ratchet checked by a test). New code must pass; existing entries are tolerated temporarily.
3. Fail CI if the baseline grows; shrink it in every conversion PR.
4. Record each baseline and its current size in `docs/observability.md`.

## 5. Finish

Once the Gaps section and baselines are empty, remove both sections, set `Last swept`, and switch to the [maintenance pass](maintenance.md).

In the final report, state: what was kept and why, what was replaced with whose approval, what still depends on legacy names, and baseline sizes before vs after.
