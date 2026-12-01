# How to Use telemetrygen to Separate Missing Application Spans from a Broken Grafana Alloy Trace Pipeline

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, OpenTelemetry, Telemetrygen, Troubleshooting

Description: Inject a small synthetic trace through the application's Alloy entry point and use receiver, processor, exporter, and backend evidence to locate missing spans.

When an application's traces disappear, changing instrumentation and collector settings together makes the diagnosis harder. Send a small, identifiable trace through the application's existing Alloy entry point first. If it arrives in the backend, you have evidence that the tested route works without depending on application span creation.

That conclusion has limits: the synthetic request must use the same network path, protocol, credentials, tenant, and relevant routing attributes. A successful test from the collector host does not prove that a restricted application Pod can reach it.

## Prepare a controlled generator

Install a selected version from the [OpenTelemetry telemetrygen project](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/cmd/telemetrygen). For example, with a compatible Go toolchain:

```bash
go install github.com/open-telemetry/opentelemetry-collector-contrib/cmd/telemetrygen@v0.166.0
telemetrygen traces --help
```

Ensure your Go binary installation directory is on `PATH`. Record the selected version with your test results. The generator is an evolving tool, so verify flags against its own help rather than assuming an older example still applies.

For an intentionally plaintext OTLP/gRPC receiver on the same host:

```bash
telemetrygen traces \
  --otlp-endpoint 127.0.0.1:4317 \
  --otlp-insecure \
  --service alloy-pipeline-probe \
  --traces 1 \
  --child-spans 1
```

This asks one worker for one trace with a child span. Trace counts and span counts differ; inspect the emitted data before comparing counters. Use a real Alloy hostname when running elsewhere. `0.0.0.0` is a listening address, not the destination to copy into client settings.

For OTLP/HTTP, explicitly select HTTP and its receiver port:

```bash
telemetrygen traces \
  --otlp-endpoint 127.0.0.1:4318 \
  --otlp-http --otlp-insecure \
  --service alloy-pipeline-probe \
  --traces 1 --child-spans 1
```

Remove the plaintext flag for TLS and configure the required trust and authentication. The [versioned generator configuration](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/telemetrygen/internal/config/config.go) distinguishes resource attributes, per-span attributes, and request headers. Reproduce any attributes used by your routing or sampling rules.

## Observe the entry point

Capture Alloy's `/metrics` before and after the test and inspect the component's logs. Look for receiver accepted/refused spans, exporter sent/failed spans, and queue activity. Use names actually exposed by the installed build; embedded OpenTelemetry versions can change metric naming.

The [OTLP receiver reference](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.receiver.otlp/) makes an important distinction: listening is separate from forwarding. An empty `output.traces` list gives traces no downstream consumer. Check the loaded graph, including every intermediate processor.

For an isolated local test, this complete configuration prints accepted spans:

```alloy
otelcol.receiver.otlp "probe" {
  grpc {
    endpoint = "127.0.0.1:4317"
  }
  http {
    endpoint = "127.0.0.1:4318"
  }
  output {
    traces = [otelcol.exporter.debug.probe.input]
  }
}

otelcol.exporter.debug "probe" {
  verbosity = "detailed"
}
```

The [debug exporter](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.exporter.debug/) is experimental in Alloy 1.22. Start this isolated diagnostic file with the matching stability level and separate storage:

```bash
alloy validate --stability.level=experimental /tmp/trace-probe.alloy
alloy run --stability.level=experimental \
  --server.http.listen-addr=127.0.0.1:12346 \
  --storage.path=/tmp/alloy-trace-probe-data /tmp/trace-probe.alloy
```

Do not bind these ports if another local collector owns them. This standalone example tests receipt and printing only. To inspect an existing pipeline, add a temporary debug consumer at the specific boundary being investigated while retaining its production consumer. Printing before a sampler proves receipt, not survival through sampling. Detailed output can expose span attributes; limit its scope and remove it after diagnosis.

## Interpret the first missing observation

| Observation | Investigation to prioritize |
| --- | --- |
| Generator cannot export | DNS, protocol, listener, TLS, authentication, network policy |
| Receiver accepts; no downstream activity | Consumer graph, filters, sampling, routing |
| Exporter failures or growing queue | Backend endpoint, credentials, limits, availability |
| Exporter accepts; search is empty | Tenant, time range, backend ingestion/query path |
| Synthetic trace appears; application trace does not | Application instrumentation, sampling, endpoint, shutdown flushing |

Wait for configured batch and tail-sampling delays before declaring failure. A deliberately selective sampler may correctly drop the probe; choose attributes that match a keep policy in staging.

## Search for the exact test identity

Grafana's [trace verification guide](https://grafana.com/docs/learning-paths/send-traces-alloy/view-traces/) walks through selecting the traces data source and searching. Use a time range covering the test and this TraceQL selector:

```traceql
{ resource.service.name = "alloy-pipeline-probe" }
```

If routing rewrites the resource, search using the value observed after that transformation. Read partial-success rejection counts and errors rather than treating any response as proof every span was accepted. Finish by comparing a real application request with the working probe, preserving the same route while changing only the producer.
