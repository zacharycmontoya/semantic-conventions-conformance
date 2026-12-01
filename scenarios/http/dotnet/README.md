# .NET HTTP conformance scenarios

Two workloads: an ASP.NET Core server and a `System.Net.Http.HttpClient` client,
each measured with either OpenTelemetry .NET or dd-trace-dotnet.

On .NET 10 those instrumentations are mostly subscriptions rather than
implementations. `System.Net.Http` and ASP.NET Core emit the spans and metrics
themselves, and a package here turns that on and exports it. So a divergence a
scenario records is usually the platform's to close rather than the package's,
and its `conformance.yaml` says which.

```text
aspnetcore/scenarios/                    what the server does, no OTel
aspnetcore/opentelemetry-aspnetcore/     the launcher, and server/
aspnetcore/opentelemetry-aspnetcore/dd-trace-dotnet/server/  Datadog run configuration
httpclient/scenarios/                    what the client does, no OTel
httpclient/opentelemetry-http/           the launcher, and client/
httpclient/opentelemetry-http/dd-trace-dotnet/client/         Datadog run configuration
```

[`http-dotnet-conformance.slnx`](http-dotnet-conformance.slnx) is the build
root. It lists the shared projects under [`tools/`](../../../tools) alongside
these four rather than restating them, so `dotnet build` here compiles every
project a .NET HTTP scenario depends on, including both tooling test projects.

## Building and testing

Run these commands from this directory:

```sh
dotnet build http-dotnet-conformance.slnx
dotnet test --solution http-dotnet-conformance.slnx --no-build
```

## What the launchers add

A .NET instrumentation is a package the SDK subscribes through, not a decorator
a scenario wraps its client or server in:

```csharp
using var sdk = ScenarioSdk.Initialize(
    tracing => tracing.AddHttpClientInstrumentation(),
    metrics => metrics.AddHttpClientInstrumentation());
```

So unlike a framework instrumented by decoration, the workload projects here
have nothing to hand their launcher — they are plain, and the launcher's whole
job is to build the SDK before the workload starts. They stay separate projects
anyway, because that is what keeps the instrumentation packages out of the
workload and lets a second instrumentation of the same library measure the same
program.

The server declares its routes as ASP.NET Core minimal APIs, because that
declaration is what the instrumentation reports `http.route` from:

```csharp
app.MapGet("/users/{userId}", AnswerAsync);
```

`/users/123` arrives, `GET /users/{userId}` is recorded. Answering is a lookup
of the concrete request in the shared
[contract](../../../tools/http/test-client/contract.yaml), identical for every
framework, so a route here says only what its template is.

## Versions

[`Directory.Packages.props`](Directory.Packages.props) pins the instrumentation
releases both packages measure, so a client and a server can never report
coverage from two different releases. The SDK they export through is pinned in
[`tools/dotnet`](../../../tools/dotnet) instead, because MSBuild resolves those
pins per directory tree and `tools/` is outside this one.

[`global.json`](global.json) pins the .NET SDK that builds all of it. `dotnet`
reads it from the working directory upward rather than from a project's path,
so it holds for a scenario run and for `dotnet build` here, and a build started
from outside this directory does not see it.

## Running one

```sh
otel-conformance scenarios/http/dotnet/aspnetcore/opentelemetry-aspnetcore/server
otel-conformance scenarios/http/dotnet/httpclient/opentelemetry-http/client
```

A package's `setup:` is `otel-conformance-dotnet build` and its `run:` is
`otel-conformance-dotnet run`, so the launcher publishes the project the
scenario directory belongs to and then starts what it published. The measured
process is the scenario and not a toolchain wrapper that would restore and
compile on the clock. See [`tools/dotnet`](../../../tools/dotnet).

## Switching to dd-trace-dotnet (prototype)

Choose the instrumentation directory to switch tracers. Both modes compile the
existing application and execute the same workload and HTTP contract. Each has
its own `instrumentation_library` and output directory, so results stay
separate and identify the instrumentation being measured.

The Datadog configurations select the [Datadog registry](../../../tools/datadog/README.md),
which imports the upstream HTTP conventions and declares the SDK's sampling
and OTLP export metadata. OpenTelemetry runs keep the upstream registry.

The Datadog variant requires a tracer build that supports OTLP trace and metric
export and `DD_TRACE_OTEL_SEMANTICS_ENABLED`. Supply `dd-dotnet` on `PATH`, or
point the launcher at a specific executable. To test a local tracer build,
also supply its `artifacts/monitoring-home`:

```sh
export OTEL_CONFORMANCE_DD_DOTNET=/absolute/path/to/dd-dotnet
export DD_DOTNET_TRACER_HOME=/absolute/path/to/dd-trace-dotnet/artifacts/monitoring-home

otel-conformance scenarios/http/dotnet/httpclient/opentelemetry-http/dd-trace-dotnet/client --report-only
otel-conformance scenarios/http/dotnet/aspnetcore/opentelemetry-aspnetcore/dd-trace-dotnet/server --report-only
```

Run these from the repository root, with the same Python tools and Weaver
installation used for the OpenTelemetry scenarios. `DD_DOTNET_TRACER_HOME` is
optional when the executable ships with the tracer you want to test. A
`dd-trace` executable installed with `dotnet tool install dd-trace` can also
be selected through `OTEL_CONFORMANCE_DD_DOTNET`.

To switch back, run the `opentelemetry-http/client` or
`opentelemetry-aspnetcore/server` commands above. No rebuild flag or package
change is needed: each configuration's `setup:` publishes the same project in
the selected mode.

The Datadog configurations call
`otel-conformance-dotnet build --instrumentation dd-trace-dotnet`. This sets
the MSBuild property
`ConformanceInstrumentation=datadog`, which excludes SDK initialization
and OpenTelemetry SDK and instrumentation references from the existing
application. Restore, build and publish artifacts for this mode live under
`artifacts/dd-trace-dotnet`, keeping them separate from the default OTel build.
`otel-conformance-dotnet run-datadog` injects
the profiler into the published application through `dd-dotnet run`, after the
build and outside the external HTTP driver. The tracer exports directly to the
runner's OTLP receiver over HTTP/protobuf; no Datadog Agent is required. Its
configuration selects only the HTTP meter and disables runtime and span-derived
metrics, matching the signals measured by the OpenTelemetry variants. The
tracer's process-exit shutdown exports the telemetry.

`--report-only` records semantic convention differences while you iterate;
remove it to make those differences fail the run. CI compiles both modes of
the existing applications. Datadog runs are excluded from automatic CI
measurements until a compatible tracer distribution is pinned and installed
there.
