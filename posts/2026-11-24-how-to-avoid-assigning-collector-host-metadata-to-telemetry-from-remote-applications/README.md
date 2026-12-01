# How to Avoid Assigning Collector Host Metadata to Telemetry from Remote Applications

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, Collector

Description: Separate local host enrichment from forwarded telemetry so a gateway Collector does not attach its own machine identity to remote applications.

Several applications send telemetry to a central Collector, and suddenly their metrics all appear under the gateway's hostname. The applications may be exporting correctly. A resource detector in the gateway's pipeline can add information about the machine running the Collector to data produced elsewhere.

A resource describes the observed entity, which is not necessarily the process transporting its telemetry. That distinction matters for gateways, remote scrapers, and agents observing other processes. [Resource specification](https://opentelemetry.io/docs/specs/otel/resource/).

## Find where the incorrect identity first appears

Choose one application instance with a known host identity. Compare its resource before the gateway with the resource after processing. Inspect the resource-level `host.name`, `host.id`, and relevant cloud attributes; an identically named span or metric data-point attribute is a different location.

Use a staging copy of the pipeline and a `debug` exporter with `verbosity: detailed` to inspect resource attributes. Keep the sample small and synthetic because detailed output includes telemetry contents. The exporter is a diagnostic destination, not a storage backend. [Debug exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/main/exporter/debugexporter/README.md).

Check every processor in the affected signal's active pipeline. Look for system or cloud resource detection, environment-derived attributes, and resource transformations that set a hostname. Merely defining a processor elsewhere in the configuration does not enable it; its pipeline reference matters. [Collector configuration](https://opentelemetry.io/docs/collector/configuration/).

## Understand why `override: false` is insufficient

The resource detection processor reads its own execution environment. For example, the system detector can obtain the local hostname, while cloud detectors query metadata associated with the Collector's environment. They do not discover each remote application's machine by inspecting an OTLP connection. [Resource detection documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.153.0/processor/resourcedetectionprocessor/README.md).

Setting `override: false` preserves attributes already present, but detected attributes can still fill missing keys. A remote resource without `host.name` can therefore acquire the gateway's hostname. Preserving an incoming `host.id` also does not make an unrelated detected `host.name` correct. The processor applies its detected resource to the resource groups passing through it. [Resource merge implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.153.0/processor/resourcedetectionprocessor/internal/resourcedetection.go), [processor application](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.153.0/processor/resourcedetectionprocessor/resourcedetection_processor.go).

Remove inappropriate local detection from the remote-data path. Populate missing application identity at its source, or use enrichment backed by an authoritative association with that application. An unknown host is preferable to confidently assigning the wrong one.

## Give local measurements their own pipeline

If the same Collector also gathers its machine's host metrics, keep that receiver separate from forwarded OTLP data. The following is a minimal diagnostic configuration for a Collector running directly on a host. It uses component names documented for contrib 0.153.0; check your installed distribution and release before copying them. Older releases may use the names `hostmetrics` and `resourcedetection`.

Save it as `host-attribution.yaml`:

```yaml
receivers:
  otlp/remote:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
  host_metrics/local:
    collection_interval: 30s
    scrapers:
      cpu: {}

processors:
  resource_detection/local:
    detectors: [system]
    timeout: 2s
    override: false
    system:
      hostname_sources: [os]

exporters:
  debug/remote:
    verbosity: detailed
  debug/local:
    verbosity: detailed

service:
  pipelines:
    metrics/remote:
      receivers: [otlp/remote]
      exporters: [debug/remote]
    traces/remote:
      receivers: [otlp/remote]
      exporters: [debug/remote]
    logs/remote:
      receivers: [otlp/remote]
      exporters: [debug/remote]
    metrics/local:
      receivers: [host_metrics/local]
      processors: [resource_detection/local]
      exporters: [debug/local]
```

The hostname detector is reachable only from the local host-metrics pipeline. The remote pipelines preserve the resources they receive. The [host-metrics receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.153.0/receiver/hostmetricsreceiver/README.md) gathers host measurements; it does not remotely discover arbitrary application hosts. Containerized host collection needs additional filesystem and detector configuration, so do not treat this direct-host example as a Kubernetes node-monitoring deployment.

Validate using your installed binary:

```bash
otelcol-contrib validate --config=host-attribution.yaml
```

The receiver deliberately binds to loopback for a local reproduction. Use a locally running test sender, or adapt your existing authenticated and encrypted receiver for a staging test. Retain production buffering, resource limits, and export settings when applying the pipeline separation to a real gateway.

## Verify both populated and missing identities

Send three synthetic resources through the remote path: one with host A, one with host B, and one without host attributes. Confirm that A and B remain distinct and the third does not acquire the Collector's identity. Then inspect the local CPU metrics separately; those should carry the locally detected hostname.

Repeat the comparison after the real export boundary. If attributes are correct at the gateway output but wrong in queries, investigate backend mapping or another downstream processor. If they are already wrong at gateway input, fix the upstream SDK or agent first.

Keep the Collector's own operational telemetry separate from application identity as well. A gateway centralizes transport and processing for multiple sources; sharing that endpoint does not make those sources one host. [Gateway deployment pattern](https://opentelemetry.io/docs/collector/deploy/gateway/).
