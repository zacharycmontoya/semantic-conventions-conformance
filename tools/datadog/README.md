# Datadog conformance registry

[`registry/`](registry) extends OpenTelemetry semantic conventions 1.45.0 for
Datadog HTTP conformance runs. It imports upstream HTTP spans, HTTP/DNS metrics
and resource entities, then declares the Datadog SDK's transport metadata:

| Attribute | Signal | Type |
| --- | --- | --- |
| `_dd.p.dm` | Span | `string` |
| `_sampling_priority_v1` | Span | `int` |
| `datadog.sdk.semantics` | Resource | `string` |
| `_dd.sdk.otlp_export` | Resource | `string` |

`_dd.sdk.otlp_export` is a string because the SDK currently exports the literal
string `"true"`. These are typed declarations: incorrect attribute types continue to fail
validation. Unknown attributes, invalid HTTP metric dimensions, missing scope
schema URLs and other upstream findings remain checked.

The span metadata is attached to HTTP client/server refinements, and the
resource metadata is described by the `datadog.sdk` entity. The local schema URL
identifies this development registry; it does not refer to a published schema.

A Datadog `conformance.yaml` selects the extension through its ordinary registry
setting (the path is relative to that file):

```yaml
weaver:
  registry: ../../../../../../../tools/datadog/registry
```

Both .NET Datadog scenarios use this registry. OpenTelemetry scenarios continue
to use the HTTP runner's upstream registry. The pinned upstream dependency in
[`manifest.yaml`](registry/manifest.yaml) must stay aligned with
[`SEMCONV_REF`](../http/runner/src/http_conformance/versions.env).

To check the registry with the repository-pinned Weaver:

```sh
weaver registry check --registry tools/datadog/registry --v2
```

For offline validation, a copy of this registry can point its manifest's
`dependencies[].registry_path` at a local checkout of the pinned upstream
`model/` directory. The declarations and imports stay the same.
