# How to Migrate request Header Conditions to otelcol Metadata Paths in the Alpha OpenTelemetry Routing Connector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, OTTL, Routing

Description: Migrate deprecated request-context routing to Collector metadata paths, handle multivalue headers explicitly, and verify matching, nonmatching, and missing HTTP metadata.

---

Older routing configurations commonly use `context: request` and a condition such as `request["X-Tenant-ID"] == "acme"`. In **otelcol-contrib v0.166.0**, that context is deprecated. The replacement uses `otelcol.client.metadata` for client metadata or `otelcol.grpc.metadata` for incoming gRPC metadata.

The migration needs more than a path rename: the metadata value can contain multiple strings. Verify indexing, receiver metadata inclusion, and the lifetime of the request context before deploying the change.

## Compare the old and new expressions

An old table entry might look like this:

```yaml
- context: request
  condition: request["X-Tenant-ID"] == "acme"
  pipelines: [logs/acme]
```

For HTTP, use an explicit single-value policy:

```yaml
- context: otelcol
  condition: >-
    otelcol.client.metadata["x-tenant-id"] != nil and
    Len(otelcol.client.metadata["x-tenant-id"]) == 1 and
    otelcol.client.metadata["x-tenant-id"][0] == "acme"
  action: move
  pipelines: [logs/acme]
```

The [routing connector documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/connector/routingconnector/README.md) describes the deprecated context and the replacement paths. This condition rejects absent or multivalue metadata from the Acme route rather than arbitrarily selecting one tenant value.

In this release, the [metadata accessor implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxotelcol/otelcol.go) returns a slice when no index is supplied and an individual string when indexed. Comparing the unindexed collection directly with `"acme"` does not produce the intended match. The missing-key check and length check make the expected shape explicit.

## Enable metadata on the receiving protocol

Use this complete local fixture:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
        include_metadata: true
connectors:
  routing/header:
    error_mode: propagate
    default_pipelines: [logs/other]
    table:
      - context: otelcol
        condition: >-
          otelcol.client.metadata["x-tenant-id"] != nil and
          Len(otelcol.client.metadata["x-tenant-id"]) == 1 and
          otelcol.client.metadata["x-tenant-id"][0] == "acme"
        action: move
        pipelines: [logs/acme]
exporters:
  file/acme:
    path: acme.jsonl
  file/other:
    path: other.jsonl
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs/in:
      receivers: [otlp]
      exporters: [routing/header]
    logs/acme:
      receivers: [routing/header]
      exporters: [file/acme]
    logs/other:
      receivers: [routing/header]
      exporters: [file/other]
```

The [OTLP receiver settings](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/config.md) expose `include_metadata` on the protocol configuration. Enabling it elsewhere does not automatically affect this HTTP receiver.

Client metadata lookup is case-insensitive in the [Collector client implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/client/client.go). Lowercase names keep the configuration consistent with typical metadata conventions. Header values remain case-sensitive in this equality comparison.

Validate and start the pinned Collector in a fresh directory:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

## Test present, nonmatching, and absent headers

From another terminal, send the same small payload with three header cases:

```bash
payload='{"resourceLogs":[{"scopeLogs":[{"logRecords":[{"body":{"stringValue":"header-check"}}]}]}]}'
for tenant in acme beta; do
  curl --fail-with-body --silent --show-error \
    -H 'Content-Type: application/json' -H "X-Tenant-ID: $tenant" \
    --data-binary "$payload" http://127.0.0.1:14318/v1/logs
done
curl --fail-with-body --silent --show-error \
  -H 'Content-Type: application/json' --data-binary "$payload" \
  http://127.0.0.1:14318/v1/logs
```

After graceful shutdown, count records inside the output envelopes:

```bash
jq -s '[.[].resourceLogs[].scopeLogs[].logRecords[]] | length' acme.jsonl
jq -s '[.[].resourceLogs[].scopeLogs[].logRecords[]] | length' other.jsonl
```

Expect one Acme record and two default records. Repeat with `include_metadata: false` as a negative control: all three should take the default route. Compare the old and new rules in separate test runs to confirm your intended migration behavior.

For an incoming gRPC-specific condition, the corresponding path is `otelcol.grpc.metadata["x-tenant-id"][0]`, with the same explicit presence and length policy. The [gRPC accessor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/contexts/internal/ctxotelcol/grpc.go) reads incoming gRPC context; an HTTP request does not populate that transport-specific source. Exercise your actual gRPC client separately.

## Keep routing near the receiver

Request metadata is context carried between Collector components, not automatically a resource attribute in exported telemetry. Processors that batch or rebuild context can change its availability. Route before such a boundary, or deliberately preserve only the required metadata using a configuration verified for that processor.

This header predicate classifies the whole remaining payload. It does not authenticate the tenant or validate every record's resource attributes. Derive or validate tenant identity at a trusted ingress boundary, and keep unknown identities on a deliberate default path. Avoid copying authorization headers into telemetry just to debug routing.

The successful migration preserves destination membership for ordinary requests while making missing and ambiguous header values explicit. Keep those cases in your regression fixture whenever you upgrade the alpha connector.
