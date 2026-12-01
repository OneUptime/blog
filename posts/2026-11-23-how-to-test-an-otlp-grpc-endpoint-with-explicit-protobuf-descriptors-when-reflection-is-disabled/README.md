# How to Test an OTLP gRPC Endpoint with Explicit Protobuf Descriptors When Reflection Is Disabled

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, gRPC, Grpcurl, Protobuf, Troubleshooting

Description: Test OTLP gRPC exports without reflection using official proto files, complete descriptor sets, correctly encoded IDs, and a trace you can verify.

Running `grpcurl collector:4317 list` can fail because the endpoint does not expose server reflection. That failure does not establish that OTLP ingestion is broken. Reflection supplies a schema; the OTLP export RPC can work without it.

Give `grpcurl` the schema locally, invoke `Export`, and then verify a real test span. The tool accepts JSON at the command line and converts it to binary protobuf for gRPC. Its [schema documentation](https://github.com/fullstorydev/grpcurl#descriptor-sources) describes both source files and compiled descriptor sets.

## Load the complete OTLP schema

You need Git, [grpcurl](https://github.com/fullstorydev/grpcurl/releases), and Python 3 for the payload generator below. Run these commands in a diagnostic directory. This example pins the official proto repository to [v1.11.1](https://github.com/open-telemetry/opentelemetry-proto/releases/tag/v1.11.1):

```bash
git clone --depth 1 --branch v1.11.1 \
  https://github.com/open-telemetry/opentelemetry-proto.git

PROTO_ROOT="$(pwd)/opentelemetry-proto"
TRACE_PROTO=opentelemetry/proto/collector/trace/v1/trace_service.proto
TRACE_RPC=opentelemetry.proto.collector.trace.v1.TraceService/Export

grpcurl -import-path "$PROTO_ROOT" -proto "$TRACE_PROTO" \
  describe opentelemetry.proto.collector.trace.v1.TraceService
```

The import root is the repository root. The [trace service definition](https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/v1.11.1/opentelemetry/proto/collector/trace/v1/trace_service.proto) imports `opentelemetry/proto/trace/v1/trace.proto`, which imports common and resource definitions. Copying only `trace_service.proto`, or setting the import root to its immediate directory, leaves those dependencies unresolved.

The description should show `Export` taking `ExportTraceServiceRequest` and returning `ExportTraceServiceResponse`. This is an offline schema check: local `list` or `describe` output does not prove that a remote server implements the service. Supplying `-proto` or `-protoset` disables reflection by default, as documented in the [grpcurl flags](https://raw.githubusercontent.com/fullstorydev/grpcurl/master/cmd/grpcurl/grpcurl.go).

## Call the endpoint explicitly

For a local receiver configured for plaintext gRPC:

```bash
OTLP_TARGET=localhost:4317

grpcurl -plaintext -connect-timeout 5 -max-time 10 \
  -import-path "$PROTO_ROOT" -proto "$TRACE_PROTO" \
  -d '{}' "$OTLP_TARGET" "$TRACE_RPC"
```

Use the receiver's configured address. Port 4317 is the OTLP/gRPC default, but deployments can choose another port. The target is `host:port`; `/v1/traces` belongs to OTLP/HTTP. A successful empty export usually prints `{}`. It exercises the RPC without sending a span, so it cannot establish that real telemetry reaches storage. See the [OTLP transport specification](https://opentelemetry.io/docs/specs/otlp/).

For a TLS endpoint with a private CA and bearer authentication, replace the invocation with:

```bash
# Set OTLP_TOKEN through your normal credential mechanism first.
grpcurl -cacert ./collector-ca.pem -connect-timeout 5 -max-time 10 \
  -expand-headers -H 'Authorization: Bearer ${OTLP_TOKEN}' \
  -import-path "$PROTO_ROOT" -proto "$TRACE_PROTO" \
  -d '{}' telemetry.example.com:4317 "$TRACE_RPC"
```

TLS is the default. Omit `-cacert` when the system trust store already trusts the server. For mutual TLS, add `-cert ./client.pem -key ./client-key.pem`. `-insecure` skips certificate verification; it does not select plaintext. The quoted header uses grpcurl's environment expansion so the token is not placed directly in its command-line arguments. These options are defined in the [CLI source](https://raw.githubusercontent.com/fullstorydev/grpcurl/master/cmd/grpcurl/grpcurl.go).

## Generate a valid test span

There is an important encoding boundary here. grpcurl's [JSON parser](https://raw.githubusercontent.com/fullstorydev/grpcurl/master/format.go) uses generic protobuf JSON mapping. Consequently, `traceId` and `spanId` must contain base64-encoded bytes, following the [ProtoJSON rules](https://protobuf.dev/programming-guides/json/). OTLP/HTTP JSON instead requires hexadecimal IDs under its [OTLP-specific encoding rules](https://opentelemetry.io/docs/specs/otlp/#json-protobuf-encoding).

Do not paste a hex ID into grpcurl unchanged: hexadecimal characters can also be valid base64 characters, producing the wrong bytes without a JSON syntax error.

Generate fresh IDs and current timestamps:

```bash
python3 - <<'PY'
import base64
import json
import secrets
import time

trace_id = secrets.token_bytes(16)
span_id = secrets.token_bytes(8)
end = time.time_ns()
payload = {
    "resourceSpans": [{
        "resource": {"attributes": [{
            "key": "service.name",
            "value": {"stringValue": "grpcurl-otlp-check"}
        }]},
        "scopeSpans": [{
            "scope": {"name": "manual-otlp-check"},
            "spans": [{
                "traceId": base64.b64encode(trace_id).decode("ascii"),
                "spanId": base64.b64encode(span_id).decode("ascii"),
                "name": "descriptor-export-check",
                "kind": 1,
                "flags": 1,
                "startTimeUnixNano": str(end - 1_000_000),
                "endTimeUnixNano": str(end)
            }]
        }]
    }]
}
with open("trace.json", "w") as output:
    json.dump(payload, output, indent=2)
print("Trace ID for backend lookup:", trace_id.hex())
PY

grpcurl -plaintext -connect-timeout 5 -max-time 10 \
  -import-path "$PROTO_ROOT" -proto "$TRACE_PROTO" \
  -d @ "$OTLP_TARGET" "$TRACE_RPC" < trace.json
```

Apply the same TLS and authentication options from the earlier example when needed. This request sends one synthetic span. The [span schema](https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/v1.11.1/opentelemetry/proto/trace/v1/trace.proto) requires a 16-byte trace ID and an 8-byte span ID; timestamps are Unix nanoseconds. Decimal strings preserve their 64-bit precision in JSON.

Inspect the response as well as the exit status. `partialSuccess.rejectedSpans` reports rejected spans, and `partialSuccess.errorMessage` may contain a warning even when the rejection count is zero. Those fields are defined in the [export response](https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/v1.11.1/opentelemetry/proto/collector/trace/v1/trace_service.proto).

Search your backend for the printed hexadecimal trace ID and service `grpcurl-otlp-check` in the current time window. If export succeeds but the span is missing, inspect downstream exporter failures, routing, and sampling. Acceptance by this receiver alone does not verify the rest of the pipeline.

## Package descriptors for repeatable checks

If `protoc` is installed, build a self-contained descriptor set:

```bash
protoc --proto_path="$PROTO_ROOT" \
  --descriptor_set_out=otlp.protoset --include_imports \
  "$TRACE_PROTO" \
  opentelemetry/proto/collector/metrics/v1/metrics_service.proto \
  opentelemetry/proto/collector/logs/v1/logs_service.proto

grpcurl -protoset otlp.protoset list

grpcurl -plaintext -connect-timeout 5 -max-time 10 \
  -protoset otlp.protoset -d @ \
  "$OTLP_TARGET" "$TRACE_RPC" < trace.json
```

`--include_imports` packages the dependencies grpcurl needs. Use `-protoset` instead of the `-proto` and `-import-path` options. Keep the descriptor set with its source revision; see the [protoset instructions](https://github.com/fullstorydev/grpcurl#protoset-files).

The included [metrics](https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/collector/metrics/v1/metrics_service.proto) and [logs](https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/collector/logs/v1/logs_service.proto) schemas expose these corresponding RPCs:

| Signal | RPC |
| --- | --- |
| Metrics | `opentelemetry.proto.collector.metrics.v1.MetricsService/Export` |
| Logs | `opentelemetry.proto.collector.logs.v1.LogsService/Export` |

Use a matching request body for each signal. Adding its descriptor locally does not enable that signal on the server.

If imports fail, repair the local schema paths. If an explicit export returns `Unimplemented`, check the service name, proxy routing, and enabled receiver pipeline. If it returns `Unauthenticated` or `PermissionDenied`, check endpoint credentials and access policy. The [gRPC status definitions](https://grpc.io/docs/guides/status-codes/) help distinguish these failures without changing the server's reflection configuration.

## References

- [grpcurl usage and descriptor sources](https://github.com/fullstorydev/grpcurl)
- [OpenTelemetry protocol definitions](https://github.com/open-telemetry/opentelemetry-proto)
- [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)
- [Protobuf JSON mapping](https://protobuf.dev/programming-guides/json/)
