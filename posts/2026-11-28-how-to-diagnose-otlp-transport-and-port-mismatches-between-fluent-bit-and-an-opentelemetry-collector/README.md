# How to Diagnose OTLP Transport and Port Mismatches Between Fluent Bit and an OpenTelemetry Collector

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, OpenTelemetry, OTLP, Troubleshooting

Description: Diagnose Fluent Bit OTLP delivery failures by matching transport, listener ports, TLS, and Kubernetes Service routing, then verify the path with a log canary.

A Fluent Bit agent can resolve the Collector hostname and open a TCP connection while every log export still fails. The port may lead to the wrong OTLP transport, a Service may forward to the wrong target, or the Collector may have no logs pipeline using that receiver.

Work from the sender toward the receiver. Record the effective Fluent Bit output configuration, the Collector configuration, and any proxy or Kubernetes Service between them before changing settings.

## Separate the transport from the HTTP version

Current Fluent Bit supports both OTLP/HTTP and OTLP/gRPC. The OpenTelemetry output defaults to HTTP with protobuf. Set `grpc on` to select gRPC; `http2 on` by itself still sends OTLP/HTTP. The plugin automatically enables HTTP/2 when gRPC is enabled. These options are documented in the [OpenTelemetry output reference](https://docs.fluentbit.io/manual/data-pipeline/outputs/opentelemetry) and exist in the [Fluent Bit 5.1.4 output source](https://github.com/fluent/fluent-bit/blob/v5.1.4/plugins/out_opentelemetry/opentelemetry.c).

| Sender configuration | Receiver transport | Conventional port |
| --- | --- | --- |
| `grpc off`, `http2 off` | OTLP/HTTP | 4318 |
| `grpc off`, `http2 on` | OTLP/HTTP over HTTP/2 | 4318 |
| `grpc on` | OTLP/gRPC | 4317 |

The numbers are conventions, not protocol detection. A deployment can expose either transport on another port. OTLP defines separate HTTP request paths and gRPC service calls, even though both can use HTTP/2. See the [OTLP specification](https://opentelemetry.io/docs/specs/otlp/).

Check the installed Fluent Bit version before applying current configuration examples to an older image. Also set `Host` and `Port` explicitly: the plugin's default port is 80, not 4318.

## Establish a small known configuration

For a temporary test Collector, enable both listeners and connect the receiver to a logs pipeline:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
      grpc:
        endpoint: 0.0.0.0:4317

exporters:
  debug:
    verbosity: detailed

service:
  pipelines:
    logs:
      receivers: [otlp]
      exporters: [debug]
```

A receiver definition alone does not activate it; the pipeline reference does. Explicit bindings matter when Fluent Bit runs in another container or pod, because the Collector defaults to localhost. Restrict access to these test listeners through the surrounding network configuration. The [Collector configuration documentation](https://opentelemetry.io/docs/collector/configuration/) explains both listener binding and pipeline activation.

Use an isolated Fluent Bit process with this HTTP configuration, replacing `collector.example.internal` with the reachable Collector hostname:

```ini
[SERVICE]
    Flush       1
    Log_Level   info

[INPUT]
    Name        dummy
    Tag         otlp.check
    Dummy       {"message":"otlp-transport-check-20261128"}
    Samples     1

[OUTPUT]
    Name        opentelemetry
    Match       otlp.check
    Host        collector.example.internal
    Port        4318
    grpc        off
    http2       off
    tls         off
    Logs_uri    /v1/logs
```

The [Dummy input](https://docs.fluentbit.io/manual/data-pipeline/inputs/dummy) generates the synthetic record; `Samples 1` stops generation after one event. It does not terminate the Fluent Bit process. Run this against the temporary listener rather than adding test traffic to every production agent.

For the gRPC test, replace the output stanza with:

```ini
[OUTPUT]
    Name        opentelemetry
    Match       otlp.check
    Host        collector.example.internal
    Port        4317
    grpc        on
    tls         off
```

These examples deliberately use plaintext on a controlled test path. If the endpoint requires TLS, enable `tls` and configure the appropriate trust settings. Changing a port does not enable encryption.

## Inspect the network mapping

In Kubernetes, inspect the Service and its selected endpoints:

```bash
kubectl -n observability get service otel-collector -o yaml
kubectl -n observability get endpointslices \
  -l kubernetes.io/service-name=otel-collector -o yaml
```

For conventional ports, the Service should send its HTTP port to the Collector's HTTP listener:

```yaml
ports:
  - name: otlp-http
    port: 4318
    targetPort: 4318
  - name: otlp-grpc
    port: 4317
    targetPort: 4317
```

A Service with `port: 4318` and `targetPort: 4317` can accept TCP connections while delivering the request to a gRPC listener. Named target ports require checking the selected pod's port definitions as well. Kubernetes documents this forwarding relationship in the [Service reference](https://kubernetes.io/docs/concepts/services-networking/service/).

If direct access succeeds but proxy access fails, compare the proxy's upstream destination, TLS termination, and support for the chosen transport. Keep those variables separate from Fluent Bit parsing or buffering changes.

## Interpret each test at its actual scope

An HTTP probe can help isolate the receiver:

```bash
curl -i --connect-timeout 5 \
  -H 'Content-Type: application/json' \
  --data '{"resourceLogs":[]}' \
  http://collector.example.internal:4318/v1/logs
```

A successful response shows that this empty HTTP request reached an accepting endpoint. It does not test Fluent Bit's protobuf request, gRPC, or downstream log storage. An error is a clue to investigate, not a unique fingerprint: connection refusal points toward the listener or network path; a TLS handshake failure points toward the encryption settings; an HTTP error requires inspecting the responding server and request path.

Now find `otlp-transport-check-20261128` in the test Collector's output. The [debug exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/debugexporter/README.md) exposes record details at `detailed` verbosity. Seeing the marker proves that this Fluent Bit instance delivered a record into that Collector pipeline. Remove the temporary debug exporter afterward, since it prints record contents.

Finally, repeat with the intended production route and search for a fresh marker in the destination. Record the working transport, sender port, Service target port, TLS setting, and Collector pipeline together. That gives the next operator a complete connection contract to compare against the failing deployment.
