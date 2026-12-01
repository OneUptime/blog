# How to Fix Unknown TraceService Errors When Grafana Alloy Exports to the Wrong Tempo Port

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Grafana Tempo, OTLP, Troubleshooting

Description: Identify Tempo's OTLP ingestion endpoint and fix Alloy exports that reach a gRPC server without the OpenTelemetry TraceService.

An error like this is a valuable clue:

```text
rpc error: code = Unimplemented desc = unknown service opentelemetry.proto.collector.trace.v1.TraceService
```

The request reached something capable of returning a gRPC status, but the requested trace service was not available there. A common cause is configuring Alloy with Tempo's internal gRPC port instead of its OTLP ingestion port. A proxy routed to the wrong upstream can produce the same symptom.

## Identify the endpoint's purpose

Tempo has several listeners with different jobs:

| Common port | Purpose | Appropriate Alloy destination |
| --- | --- | --- |
| 4317 | OTLP over gRPC ingestion | `otelcol.exporter.otlp` |
| 4318 | OTLP over HTTP ingestion | `otelcol.exporter.otlphttp` |
| 3200 | Tempo HTTP server and query API | Not the normal OTLP receiver |
| 9095 | Tempo internal gRPC server | Not the normal OTLP receiver |

These are common defaults, not a contract for your installation. Read the effective [Tempo configuration](https://grafana.com/docs/tempo/latest/configuration/), rendered Helm values, and Service mappings. Port 9095 being a gRPC listener does not mean it implements every gRPC service.

The gRPC [status-code reference](https://grpc.io/docs/guides/status-codes/) defines `UNIMPLEMENTED` as an operation unavailable in the service. This differs from DNS failure, connection refusal, and certificate rejection. Increasing retry queues cannot install a missing RPC service on the destination.

## Match the exporter to the receiver

Here is a complete small Alloy pipeline for a local application's OTLP/gRPC input and a Tempo distributor on a trusted plaintext network:

```alloy
otelcol.receiver.otlp "application" {
  grpc {
    endpoint = "127.0.0.1:4317"
  }
  output {
    traces = [otelcol.exporter.otlp.tempo.input]
  }
}

otelcol.exporter.otlp "tempo" {
  client {
    endpoint = "tempo-distributor.monitoring.svc.cluster.local:4317"
    tls {
      insecure = true
    }
  }
}
```

The receiver address is where the application sends data. The exporter address is where Alloy sends it next. They may use the same port number on different hosts without being the same listener.

[`otelcol.exporter.otlp`](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.exporter.otlp/) uses gRPC. Its `insecure = true` disables TLS; retain this only where plaintext is intentionally allowed. For a TLS endpoint, configure trusted certificates and authentication as required. Certificate-verification bypasses do not repair a wrong service.

On Tempo, the relevant receiver configuration is under the distributor:

```yaml
distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
```

This is a fragment to merge into Tempo's existing configuration. An explicit reachable address matters when Alloy is in another container or Pod; a localhost-only receiver cannot accept those connections. Restrict network access to intended senders.

If the deployment exposes OTLP/HTTP, replace the exporter and update the receiver's `output.traces` reference to `otelcol.exporter.otlphttp.tempo.input`:

```alloy
otelcol.exporter.otlphttp "tempo" {
  client {
    endpoint = "http://tempo-distributor.monitoring.svc.cluster.local:4318"
  }
}
```

The [HTTP exporter](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.exporter.otlphttp/) appends the signal path to the base endpoint. For a normal base URL, do not append `/v1/traces` twice. Changing only the port in a gRPC exporter does not change its protocol.

## Follow the actual network mapping

In Kubernetes, inspect the Service Alloy addresses:

```bash
kubectl -n monitoring get service tempo-distributor -o yaml
kubectl -n monitoring get endpointslice \
  -l kubernetes.io/service-name=tempo-distributor -o yaml
```

Check `port`, `targetPort`, selected Pods, and ready endpoints. A Service can expose 4317 while forwarding to the wrong container port. Likewise, a Docker published host port can differ from the container's listening port. From another container on the same network, use the container's service name and internal port, not a host-only mapping.

If a reverse proxy is involved, verify that its gRPC route reaches the ingestion receiver. Test from Alloy's network environment. A successful TCP handshake establishes reachability only; it does not validate an OTLP export.

## Confirm the repair with a new trace

Validate Alloy's file, reload through your deployment's normal mechanism, and send one identifiable test trace through the same input the application uses. Inspect the actual `/metrics` output for receiver-accepted, exporter-sent, and exporter-failed span counters; names can vary across embedded OpenTelemetry versions. Grafana's [Alloy tracing troubleshooting guide](https://grafana.com/docs/tempo/latest/troubleshooting/send-traces/alloy/) describes these checkpoints.

Then search Tempo using the test service name and a time range covering the generated spans. Export acknowledgement establishes the next hop accepted the request; querying the trace establishes it is accessible through your backend path. If the error persists, record the resolved address, Service mapping, proxy upstream, and exact error together. That evidence usually identifies which listener is still serving the wrong API.
