# C# / ASP.NET Core / .NET Aspire

Blueprint for .NET 8+ (verified against .NET 11 + Aspire + `OpenTelemetry.*` 1.x). Adapt namespaces and project names to the solution, and confirm package versions against what the project installs.

## Project split

Split the tiny API that domain libraries call from the hosting/SDK wiring:

```text
src/
├── <App>.Telemetry/            # zero dependencies (BCL / System.Diagnostics only)
│   ├── Traced.cs               # sole ActivitySource owner + RunAsync / Run / RunNamedRootAsync
│   ├── UnitOfWork.cs           # AsyncLocal lifecycle, _ended guard, error.type survival, cancellation
│   ├── RequestContext.cs       # Set(key, primitive) -> root, active, and future child spans
│   ├── WideEvent.cs            # Enrich(key, primitive) -> root span only
│   └── ExceptionTelemetry.cs   # process-wide ActivityListener: type + inner stack traces, no messages
└── <App>.ServiceDefaults/      # references <App>.Telemetry, OpenTelemetry, ASP.NET Core
    ├── Extensions.cs           # AddServiceDefaults(), exporters, log filters, ProblemDetails
    └── Observability/
        ├── WideEventMiddleware.cs  # IStartupFilter ahead of UseExceptionHandler()
        ├── UnitOfWorkProcessor.cs  # BaseProcessor<Activity> -> OnStart / OnEnd hooks
        └── PeriodicBatchJob.cs     # BackgroundService: tick root + linked per-item Consumer roots
```

Give `<App>.Telemetry` `InternalsVisibleTo("<App>.ServiceDefaults")` so `UnitOfWork`, `ExceptionTelemetry`, and `Traced.RunNamedRootAsync` stay out of the public API while domain libraries reference `<App>.Telemetry` with zero web/OTel dependencies.

## 1. Telemetry facade (`<App>.Telemetry`)

### `UnitOfWork.cs`

```csharp
using System.Collections.Concurrent;
using System.Diagnostics;

namespace App.Telemetry;

internal sealed class UnitOfWork : IDisposable
{
    public const string ErrorTypeKey = "error.type";

    // ASP.NET Core overwrites error.type with the status code ("500") when it stops the server
    // span; OnSpanEnded puts the exception type or enriched domain code back from this property.
    private const string ErrorTypeProperty = "app.error.type";

    private static readonly AsyncLocal<UnitOfWork?> CurrentUnit = new();

    private readonly UnitOfWork? _previous;
    private volatile bool _ended;

    private UnitOfWork(Activity? root)
    {
        Root = root;
        _previous = Current;
        CurrentUnit.Value = this;
    }

    // An ended unit no longer counts, even for a Task.Run that outlived the request.
    public static UnitOfWork? Current => CurrentUnit.Value is { _ended: false } unit ? unit : null;

    public Activity? Root { get; }

    public ConcurrentDictionary<string, object?> Fields { get; } = new(StringComparer.Ordinal);

    public static UnitOfWork Begin(Activity? root) => new(root);

    public static void Leave() => CurrentUnit.Value = null;

    // HttpClient reports its timeout as TaskCanceledException wrapping TimeoutException: a failure, not cancellation.
    public static bool IsCancellation(Exception exception)
        => exception is OperationCanceledException { InnerException: not TimeoutException };

    public void Succeed() => Root?.SetTag("outcome", "success");

    public void Cancel() => Root?.SetTag("outcome", "cancelled");

    public void Fail(Exception? exception)
    {
        if (Root is null) return;

        Root.SetTag("outcome", "error");

        if (exception is null)
        {
            Root.SetStatus(ActivityStatusCode.Error);
            return;
        }

        ExceptionTelemetry.Fail(Root, exception);
        Root.SetCustomProperty(ErrorTypeProperty, ExceptionTelemetry.ErrorType(exception));
    }

    public void Enrich(string key, object? value)
    {
        Root?.SetTag(key, value);
        if (string.Equals(key, ErrorTypeKey, StringComparison.Ordinal))
        {
            Root?.SetCustomProperty(ErrorTypeProperty, value as string);
        }
    }

    public void Dispose()
    {
        _ended = true;
        CurrentUnit.Value = _previous;
    }

    public static void OnSpanStarted(Activity span)
    {
        if (Current is not { } unit) return;
        foreach (var (key, value) in unit.Fields) span.SetTag(key, value);
    }

    public static void OnSpanEnded(Activity span)
    {
        if (span.GetCustomProperty(ErrorTypeProperty) is string errorType)
        {
            span.SetTag(ErrorTypeKey, errorType);
        }
    }
}
```

### `WideEvent.cs` and `RequestContext.cs`

Primitive-only overloads reject nested objects and accidental `.ToString()` dumps at compile time:

```csharp
namespace App.Telemetry;

public static class WideEvent
{
    public static void Enrich(string key, string? value) => EnrichCore(key, value);
    public static void Enrich(string key, long value) => EnrichCore(key, value);
    public static void Enrich(string key, double value) => EnrichCore(key, value);
    public static void Enrich(string key, bool value) => EnrichCore(key, value);

    private static void EnrichCore(string key, object? value)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(key);
        UnitOfWork.Current?.Enrich(key, value);
    }
}

public static class RequestContext
{
    public static void Set(string key, string? value) => SetCore(key, value);
    public static void Set(string key, long value) => SetCore(key, value);
    public static void Set(string key, double value) => SetCore(key, value);
    public static void Set(string key, bool value) => SetCore(key, value);

    private static void SetCore(string key, object? value)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(key);
        if (UnitOfWork.Current is not { } unit) return;

        unit.Fields[key] = value;
        unit.Root?.SetTag(key, value);

        var active = System.Diagnostics.Activity.Current;
        if (active is not null && !ReferenceEquals(active, unit.Root))
        {
            active.SetTag(key, value);
        }
    }
}
```

### `ExceptionTelemetry.cs`

Keeps `Exception.Message` (which often holds failing PII/inputs) out of span exception events across your code **and** runtime/library `Activity.AddException` calls (including .NET `HttpClient`), while preserving inner-exception chains and recording each exception once at its origin span:

```csharp
using System.Diagnostics;
using System.Runtime.CompilerServices;
using System.Text;

namespace App.Telemetry;

internal static class ExceptionTelemetry
{
    private static readonly ConditionalWeakTable<Exception, object> Recorded = [];
    private static readonly object Seen = new();
    private static readonly Lazy<ActivityListener> MessageOmitter = new(CreateMessageOmitter);

    public static void OmitMessagesFromExceptionEvents() => _ = MessageOmitter.Value;

    public static void Fail(Activity? activity, Exception exception)
    {
        if (activity is null) return;

        activity.SetStatus(ActivityStatusCode.Error);
        activity.SetTag(UnitOfWork.ErrorTypeKey, ErrorType(exception));

        if (Recorded.TryAdd(exception, Seen))
        {
            activity.AddException(exception);
        }
    }

    public static string ErrorType(Exception exception) => exception.GetType().Name;

    private static ActivityListener CreateMessageOmitter()
    {
        var listener = new ActivityListener
        {
            ShouldListenTo = _ => true,
            ExceptionRecorder = (Activity _, Exception exception, ref TagList tags) =>
            {
                // Non-empty: Application Insights drops the entire exception item if message is empty.
                tags.Add("exception.message", exception.GetType().Name);
                tags.Add("exception.stacktrace", StackTraceWithoutMessages(exception));
            },
        };
        ActivitySource.AddActivityListener(listener);
        return listener;
    }

    private static string StackTraceWithoutMessages(Exception exception)
    {
        var text = new StringBuilder(exception.StackTrace);
        for (var inner = exception.InnerException; inner is not null; inner = inner.InnerException)
        {
            text.AppendLine().Append(" ---> ").Append(inner.GetType().FullName);
            if (inner.StackTrace is { } stackTrace) text.AppendLine().Append(stackTrace);
        }

        return text.ToString();
    }
}
```

### `Traced.cs`

The **only** file in the solution that owns an `ActivitySource`. Use `RunAsync` for async work (prefer adding sync `Run` overloads only if the codebase has real synchronous uninstrumented I/O — if you add `Run<T>(Func<T>)`, guard against `await Traced.Run(async () => ...)` silently binding `T = Task` and disposing the span at the first `await` by adding `[Obsolete("Use RunAsync", error: true)]` overloads for `Func<Task>` / `Func<Task<T>>`, or throwing when `result is Task or ValueTask`):

```csharp
using System.Diagnostics;
using System.Runtime.CompilerServices;

namespace App.Telemetry;

public static class Traced
{
    public const string SourceName = "App";
    private static readonly ActivitySource Source = new(SourceName);

    public static Task<T> RunAsync<T>(
        Func<Task<T>> work,
        ActivityKind? kind = null,
        [CallerFilePath] string file = "",
        [CallerMemberName] string member = "")
    {
        ArgumentNullException.ThrowIfNull(work);
        return RunInScopeAsync(() => Start(kind, SpanName(file, member)), work);
    }

    public static Task RunAsync(
        Func<Task> work,
        ActivityKind? kind = null,
        [CallerFilePath] string file = "",
        [CallerMemberName] string member = "")
    {
        ArgumentNullException.ThrowIfNull(work);
        return RunInScopeAsync(() => Start(kind, SpanName(file, member)), Returning(work));
    }

    internal static Task RunNamedRootAsync(string spanName, Func<Task> work, ActivityKind kind = ActivityKind.Consumer)
        => RunInScopeAsync(() => StartLinkedRoot(kind, spanName), Returning(work));

    // Starting the scope inside this async method isolates AsyncLocal mutations from the caller.
    private static async Task<T> RunInScopeAsync<T>(Func<Scope> start, Func<Task<T>> work)
    {
        using var scope = start();
        try
        {
            var result = await work();
            scope.Succeed();
            return result;
        }
        catch (Exception ex)
        {
            scope.HandleException(ex);
            throw;
        }
    }

    private static Func<Task<bool>> Returning(Func<Task> work) => async () => { await work(); return true; };

    private static string SpanName(string file, string member)
    {
        var typeName = Path.GetFileNameWithoutExtension(file);
        return string.IsNullOrWhiteSpace(typeName) ? member : $"{typeName}.{member}";
    }

    private static Scope Start(ActivityKind? kind, string spanName)
    {
        var isRoot = UnitOfWork.Current is null;
        var activity = Source.StartActivity(spanName, kind ?? (isRoot ? ActivityKind.Consumer : ActivityKind.Internal));
        var unit = activity is not null && isRoot ? UnitOfWork.Begin(activity) : null;
        return new Scope(activity, unit);
    }

    private static Scope StartLinkedRoot(ActivityKind kind, string spanName)
    {
        ActivityLink[] links = UnitOfWork.Current?.Root is { } batchRoot ? [new ActivityLink(batchRoot.Context)] : [];
        // Detach BEFORE StartActivity so UnitOfWorkProcessor.OnStart cannot copy the tick's fields onto the item.
        Activity.Current = null;
        UnitOfWork.Leave();

        var activity = Source.StartActivity(spanName, kind, parentContext: default, links: links);
        // Always begin a unit (even when activity is null / unsampled) so item fields never fall back to the tick.
        return new Scope(activity, UnitOfWork.Begin(activity));
    }

    private readonly struct Scope(Activity? activity, UnitOfWork? unit) : IDisposable
    {
        public void Succeed() => unit?.Succeed();

        public void HandleException(Exception ex)
        {
            if (UnitOfWork.IsCancellation(ex)) unit?.Cancel();
            else if (unit is null) ExceptionTelemetry.Fail(activity, ex);
            else unit.Fail(ex);
        }

        public void Dispose()
        {
            unit?.Dispose();
            activity?.Dispose();
        }
    }
}
```

## 2. Service wiring (`<App>.ServiceDefaults`)

### `WideEventMiddleware.cs` and `UnitOfWorkProcessor.cs`

Registered via `IStartupFilter` so it runs ahead of every service's middleware (including `UseExceptionHandler()`). Reads `IExceptionHandlerFeature` so exceptions mapped to `4xx` keep `outcome = "success"`, while `5xx` (with or without an exception) marks `"error"`, and client aborts mark `"cancelled"`:

```csharp
using System.Diagnostics;
using App.Telemetry;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Hosting;
using OpenTelemetry;

namespace App.ServiceDefaults.Observability;

internal sealed class UnitOfWorkProcessor : BaseProcessor<Activity>
{
    public override void OnStart(Activity data) => UnitOfWork.OnSpanStarted(data);
    public override void OnEnd(Activity data) => UnitOfWork.OnSpanEnded(data);
}

internal sealed class WideEventMiddleware : IStartupFilter
{
    public Action<IApplicationBuilder> Configure(Action<IApplicationBuilder> next)
        => app => { app.Use(InvokeAsync); next(app); };

    private static async Task InvokeAsync(HttpContext http, RequestDelegate next)
    {
        if (!Extensions.IsTracedRequest(http.Request.Path))
        {
            await next(http);
            return;
        }

        using var unit = UnitOfWork.Begin(Activity.Current);
        RequestContext.Set("request.id", http.TraceIdentifier);

        Exception? escaped = null;
        try
        {
            await next(http);
        }
        catch (Exception ex)
        {
            escaped = ex;
            throw;
        }
        finally
        {
            var exception = escaped ?? http.Features.Get<IExceptionHandlerFeature>()?.Error;
            var isServerError = http.Response.StatusCode >= StatusCodes.Status500InternalServerError;
            var clientGone = http.RequestAborted.IsCancellationRequested
                && !isServerError
                && (exception is null || UnitOfWork.IsCancellation(exception));

            if (clientGone) unit.Cancel();
            else if (escaped is not null || isServerError) unit.Fail(exception);
            else unit.Succeed();
        }
    }
}
```

**Logged-event exception (log-first backends only):** if the backend cannot query span attributes and the project explicitly chose a logged event beside the root span, collect the event fields alongside the root span and emit with `LogLevel.Error` when `isServerError || escaped is not null` and `LogLevel.Information` otherwise — **never** log server errors at `LogLevel.Information`:

```csharp
var level = escaped is not null || isServerError ? LogLevel.Error : LogLevel.Information;
logger.Log(level, default, eventFields.ToArray(), null, static (_, _) => "request");
```

### `PeriodicBatchJob.cs`

Gives every periodic job a tick root (`{Job}.Tick`) and one linked `Consumer` root per item (`{Job}.ProcessAsync`). A failed item fails only its own event and does not stop the tick; ticks never overlap; `RunOnceAsync` lets tests execute one tick deterministically without waiting on timers:

```csharp
using App.Telemetry;
using Microsoft.Extensions.Hosting;

namespace App.ServiceDefaults.Observability;

public abstract class PeriodicBatchJob<TItem> : BackgroundService
{
    private readonly SemaphoreSlim _oneTickAtATime = new(1, 1);

    protected abstract TimeSpan Interval { get; }
    protected virtual TimeProvider TimeProvider => TimeProvider.System;
    protected abstract Task<IReadOnlyCollection<TItem>> ReadDueAsync(CancellationToken cancellationToken);
    protected abstract Task ProcessAsync(TItem item, CancellationToken cancellationToken);
    protected virtual void CompleteTick() { }

    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await _oneTickAtATime.WaitAsync(cancellationToken);
        try
        {
            await Traced.RunNamedRootAsync($"{GetType().Name}.Tick", () => TickAsync(cancellationToken));
        }
        finally
        {
            _oneTickAtATime.Release();
        }
    }

    protected sealed override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(Interval, TimeProvider);
        do
        {
            await RunRecordedAsync(() => RunOnceAsync(stoppingToken), stoppingToken);
        }
        while (await timer.WaitForNextTickAsync(stoppingToken));
    }

    private async Task TickAsync(CancellationToken stoppingToken)
    {
        foreach (var item in await ReadDueAsync(stoppingToken))
        {
            await RunRecordedAsync(
                () => Traced.RunNamedRootAsync($"{GetType().Name}.{nameof(ProcessAsync)}", () => ProcessAsync(item, stoppingToken)),
                stoppingToken);
        }

        CompleteTick();
    }

    private static async Task RunRecordedAsync(Func<Task> run, CancellationToken stoppingToken)
    {
        await run().ConfigureAwait(ConfigureAwaitOptions.SuppressThrowing);
        stoppingToken.ThrowIfCancellationRequested();
    }

    public override void Dispose()
    {
        _oneTickAtATime.Dispose();
        base.Dispose();
        GC.SuppressFinalize(this);
    }
}
```

### `Extensions.cs`

One call (`builder.AddServiceDefaults()`) in every service's `Program.cs` wires everything:

```csharp
using System.Diagnostics;
using System.Reflection;
using App.ServiceDefaults.Observability;
using App.Telemetry;
using Azure.Monitor.OpenTelemetry.Exporter; // only if deploying to Azure Monitor
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Logging.Console;
using OpenTelemetry;
using OpenTelemetry.Logs;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

namespace Microsoft.Extensions.Hosting;

public static class Extensions
{
    public static TBuilder AddServiceDefaults<TBuilder>(this TBuilder builder)
        where TBuilder : IHostApplicationBuilder
    {
        builder.ConfigureOpenTelemetry();
        builder.Services.TryAddEnumerable(ServiceDescriptor.Transient<IStartupFilter, WideEventMiddleware>());
        // PostConfigure chains after any service's own AddProblemDetails(o => o.CustomizeProblemDetails = ...).
        builder.Services.PostConfigure<ProblemDetailsOptions>(ConfigureProblemDetails);
        return builder;
    }

    public static TBuilder ConfigureOpenTelemetry<TBuilder>(this TBuilder builder)
        where TBuilder : IHostApplicationBuilder
    {
        // Outside Development, stdout keeps only host startup/shutdown so crashes before export stay visible.
        if (!builder.Environment.IsDevelopment())
        {
            builder.Logging.AddFilter<ConsoleLoggerProvider>(category: null, LogLevel.None);
            builder.Logging.AddFilter<ConsoleLoggerProvider>("Microsoft.Hosting.Lifetime", LogLevel.Information);
            builder.Logging.AddFilter<ConsoleLoggerProvider>("Microsoft.Extensions.Hosting", LogLevel.Warning);
        }

        builder.Logging.AddOpenTelemetry(o => { o.IncludeFormattedMessage = true; o.IncludeScopes = true; });

        // Suppress framework logs that duplicate span/metric data alongside raw messages, URLs or SQL.
        builder.Logging.AddFilter<OpenTelemetryLoggerProvider>("Microsoft.AspNetCore.Diagnostics.ExceptionHandlerMiddleware", LogLevel.None);
        builder.Logging.AddFilter<OpenTelemetryLoggerProvider>("Polly", LogLevel.None);
        builder.Logging.AddFilter<OpenTelemetryLoggerProvider>("System.Net.Http.HttpClient", LogLevel.None);
        builder.Logging.AddFilter<OpenTelemetryLoggerProvider>("Microsoft.EntityFrameworkCore", LogLevel.None);
        builder.Logging.AddFilter<OpenTelemetryLoggerProvider>("Npgsql", LogLevel.None);

        ExceptionTelemetry.OmitMessagesFromExceptionEvents();

        builder.Services.AddOpenTelemetry()
            .ConfigureResource(r => ConfigureResource(r, builder))
            .WithMetrics(m => m.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation().AddRuntimeInstrumentation())
            .WithTracing(t => t
                .AddSource(Traced.SourceName)
                .AddAspNetCoreInstrumentation(o => o.Filter = ctx => IsTracedRequest(ctx.Request.Path))
                .AddHttpClientInstrumentation()
                .AddProcessor(new UnitOfWorkProcessor()));

        if (!string.IsNullOrWhiteSpace(builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"]))
        {
            builder.Services.AddOpenTelemetry().UseOtlpExporter();
        }

        var appInsights = builder.Configuration["APPLICATIONINSIGHTS_CONNECTION_STRING"];
        if (!string.IsNullOrWhiteSpace(appInsights))
        {
            builder.Services.AddOpenTelemetry().UseAzureMonitorExporter(o =>
            {
                o.ConnectionString = appInsights;
                // Override default 5 traces/sec sampler so errors are never silently dropped.
                o.TracesPerSecond = null;
                o.SamplingRatio = 1.0F;
                o.EnableTraceBasedLogsSampler = false;
            });
        }

        return builder;
    }

    internal static bool IsTracedRequest(PathString path)
        => path.StartsWithSegments("/api", StringComparison.OrdinalIgnoreCase)
            || (!path.StartsWithSegments("/health", StringComparison.OrdinalIgnoreCase)
                && !path.StartsWithSegments("/alive", StringComparison.OrdinalIgnoreCase)
                && !Path.HasExtension(path.Value));

    private static void ConfigureResource(ResourceBuilder resource, IHostApplicationBuilder builder)
    {
        if (string.IsNullOrWhiteSpace(builder.Configuration["OTEL_SERVICE_NAME"]))
        {
            resource.AddService(builder.Environment.ApplicationName);
        }

        var attrs = new Dictionary<string, object>(StringComparer.Ordinal)
        {
            ["service.version"] = builder.Configuration["SERVICE_VERSION"]
                ?? Assembly.GetEntryAssembly()?.GetCustomAttribute<AssemblyInformationalVersionAttribute>()?.InformationalVersion
                ?? "unknown",
            ["vcs.ref.head.revision"] = builder.Configuration["COMMIT_SHA"] ?? "unknown",
            ["deployment.environment.name"] = builder.Environment.EnvironmentName,
        };
        if (builder.Configuration["CLOUD_REGION"] is { Length: > 0 } region) attrs["cloud.region"] = region;
        resource.AddAttributes(attrs);
    }

    private static void ConfigureProblemDetails(ProblemDetailsOptions options)
    {
        var previous = options.CustomizeProblemDetails;
        options.CustomizeProblemDetails = ctx =>
        {
            previous?.Invoke(ctx);
            if (Activity.Current?.TraceId.ToString() is { Length: > 0 } traceId)
            {
                ctx.ProblemDetails.Extensions["traceId"] = traceId;
            }
            ctx.ProblemDetails.Extensions.TryAdd("requestId", ctx.HttpContext.TraceIdentifier);
        };
    }
}
```

## 3. Enforcement

1. **`BannedSymbols.txt` + `Microsoft.CodeAnalysis.BannedApiAnalyzers`** (attached via `Directory.Build.props` to every non-test `.csproj` except `<App>.Telemetry`, with `RS0030` as error):
   ```text
   T:System.Diagnostics.ActivitySource; Trace through Traced.RunAsync in App.Telemetry
   T:System.Console; Enrich the wide event via WideEvent.Enrich instead of writing to Console
   ```
2. **Architecture tests:**
   - `HostProjects_ReferenceServiceDefaults` — every executable project under `src/` (Web/Worker SDK or `OutputType` `Exe`, except AppHost) references `<App>.ServiceDefaults`.
   - `Telemetry_HasNoDependencies` — `<App>.Telemetry.csproj` has zero `ProjectReference`, `PackageReference`, or `FrameworkReference` elements.
   - `WideEventKeys_AreDocumentedInObservabilityDoc` — scan `src/**/*.cs` for string-literal first arguments to `WideEvent.Enrich(...)` and `RequestContext.Set(...)` and assert every key appears in `docs/observability.md`'s schema table.

## 4. Parallel-safe wide-event test harness (`tests/Shared/WideEvents.cs`)

Link a single file into feature test projects (`<Compile Include="..\Shared\WideEvents.cs" />` — not a non-test library, so the `ActivitySource` ban stays strict). Each request injects a fresh random `traceparent` and matches the completed `Server` span by `ParentSpanId`, so parallel tests and in-process fake target servers never collide. Registering the listener **after** host startup guarantees `UnitOfWorkProcessor.OnEnd` runs before the test inspects the span:

```csharp
using System.Collections.Concurrent;
using System.Diagnostics;
using Microsoft.AspNetCore.Mvc.Testing;

namespace App.Testing;

internal sealed class WideEvents : IDisposable
{
    private static readonly HttpRequestOptionsKey<ActivitySpanId> ParentSpanIdKey = new("wide-event-parent-span-id");
    private readonly ConcurrentDictionary<ActivitySpanId, Activity> _ended = new();
    private readonly ActivityListener _listener;
    private bool _listening;

    public WideEvents()
    {
        _listener = new ActivityListener
        {
            ShouldListenTo = source => string.Equals(source.Name, "Microsoft.AspNetCore", StringComparison.Ordinal),
            Sample = (ref ActivityCreationOptions<ActivityContext> _) => ActivitySamplingResult.AllDataAndRecorded,
            ActivityStopped = activity =>
            {
                if (activity.Kind == ActivityKind.Server) _ended[activity.ParentSpanId] = activity;
            },
        };
    }

    public HttpClient CreateClient<T>(WebApplicationFactory<T> factory) where T : class
    {
        var client = factory.CreateDefaultClient(new NewTraceHandler());
        if (!_listening)
        {
            ActivitySource.AddActivityListener(_listener);
            _listening = true;
        }
        return client;
    }

    public async Task<Activity> OfAsync(HttpResponseMessage response, CancellationToken ct = default)
    {
        if (response.RequestMessage?.Options.TryGetValue(ParentSpanIdKey, out var parentSpanId) != true)
            throw new InvalidOperationException("Request was not sent through WideEvents.CreateClient.");

        using var timeout = CancellationTokenSource.CreateLinkedTokenSource(ct);
        timeout.CancelAfter(TimeSpan.FromSeconds(5));
        while (!_ended.ContainsKey(parentSpanId)) await Task.Delay(10, timeout.Token);
        return _ended[parentSpanId];
    }

    public void Dispose() => _listener.Dispose();

    private sealed class NewTraceHandler : DelegatingHandler
    {
        protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
        {
            var parentSpanId = ActivitySpanId.CreateRandom();
            request.Options.Set(ParentSpanIdKey, parentSpanId);
            request.Headers.Add("traceparent", $"00-{ActivityTraceId.CreateRandom()}-{parentSpanId}-01");
            var response = await base.SendAsync(request, ct);
            response.RequestMessage ??= request;
            return response;
        }
    }
}
```

For non-HTTP adapter or job tests, add a small helper that runs the call inside `Traced.RunAsync` while listening to `Traced.SourceName`, returning the completed root `Activity` so failure, throttled, skipped and superseded telemetry paths are proven beside behaviour.
