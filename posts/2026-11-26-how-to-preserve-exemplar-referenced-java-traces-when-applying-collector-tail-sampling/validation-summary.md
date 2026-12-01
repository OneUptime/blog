# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, Prometheus, Java, Exemplars, Tail Sampling, Observability

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/README.md#policy-decision-flow
- https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/tailsamplingprocessor/internal/sampling/string_tag_filter.go
- https://github.com/prometheus/client_java/blob/v1.10.0/examples/example-exemplars-tail-sampling/README.md
- https://github.com/prometheus/client_java/blob/v1.10.0/prometheus-metrics-core/src/main/java/io/prometheus/metrics/core/exemplars/ExemplarSampler.java
- https://github.com/prometheus/client_java/blob/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-common/src/main/java/io/prometheus/metrics/tracer/common/SpanContext.java
- https://github.com/prometheus/client_java/blob/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-otel/src/main/java/io/prometheus/metrics/tracer/otel/OpenTelemetrySpanContext.java
- https://opentelemetry.io/docs/languages/java/configuration/#properties-traces
- https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars
- https://raw.githubusercontent.com/prometheus/client_java/v1.10.0/examples/example-exemplars-tail-sampling/README.md
- https://raw.githubusercontent.com/prometheus/client_java/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-common/src/main/java/io/prometheus/metrics/tracer/common/SpanContext.java
- https://raw.githubusercontent.com/prometheus/client_java/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-otel/src/main/java/io/prometheus/metrics/tracer/otel/OpenTelemetrySpanContext.java
- https://raw.githubusercontent.com/prometheus/client_java/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-otel-agent/src/main/java/io/prometheus/metrics/tracer/agent/OpenTelemetryAgentSpanContext.java
- https://raw.githubusercontent.com/prometheus/client_java/v1.10.0/prometheus-metrics-tracer/prometheus-metrics-tracer-initializer/src/main/java/io/prometheus/metrics/tracer/initializer/SpanContextSupplier.java
- https://raw.githubusercontent.com/prometheus/client_java/v1.10.0/prometheus-metrics-core/src/main/java/io/prometheus/metrics/core/exemplars/ExemplarSampler.java
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/tailsamplingprocessor/README.md
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/tailsamplingprocessor/config.go
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/v0.166.0/processor/tailsamplingprocessor/internal/sampling/string_tag_filter.go
- https://curl.se/docs/manpage.html

## Review and checks

- {"name": "Official implementation review", "result": "passed", "detail": "Verified Prometheus Java client v1.10.0 marker constants, SDK/agent bridge setters, sampled-context selection and custom exemplar bypass; checked Collector v0.166.0 string attribute evaluator and documented policy precedence."}
- {"name": "Metadata and Markdown checks", "result": "passed", "detail": "Exact scoped H1 and author; every tag exists in Tags.md; code fences balanced; no trailing whitespace; 735 whitespace-delimited words."}
- {"name": "Example syntax checks", "result": "passed", "detail": "PyYAML parsed the Collector fragment and confirmed the marker value remains a string; JSON fragment parsed; both bash fragments passed bash -n."}
- {"name": "HTTP link sweep", "result": "limited", "detail": "A supplemental urllib link sweep encountered HTTP 403 from GitHub. Official pages and corresponding versioned raw files were retrieved with web browsing; no claim that the sweep passed."}
- {"name": "Live integration", "result": "not_run", "detail": "No Java application, Collector, Prometheus or trace backend was started. End-to-end steps are a reader verification procedure, not an executed result."}
- {"name": "Independent technical review", "result": "passed", "detail": "Read the full README and verified Prometheus Java 1.10.0 shared string marker constants, both SDK and agent bridge setters, bridge discovery, sampled-context gate, rate limiting, and manually supplied trace/span ID bypass against versioned official source."}
- {"name": "Collector policy review", "result": "passed", "detail": "Verified Collector Contrib 0.166.0 exact string matching, independent positive-policy selection, drop precedence, and defaults for decision_wait and num_traces. Verified trace affinity, late-span behavior and decision cache guidance."}
- {"name": "Configuration and command checks", "result": "passed", "detail": "Independently parsed the YAML and JSON fragments with PyYAML and json; confirmed the marker retains string type and the tail_sampling/batch order. Both shell fragments passed bash -n. Verified environment variable mapping, sampler names, exemplar API parameters and curl GET/url-encoding options against official documentation."}
- {"name": "Metadata and scope", "result": "passed", "detail": "Title exactly matches scope id 6, author matches repository convention, and all six tags exist in Tags.md. The article addresses retaining Java exemplar destinations under Collector tail sampling. Fences are balanced and no trailing whitespace was found."}
- {"name": "Links and example classification", "result": "passed", "detail": "Referenced versioned source paths were independently retrieved through the corresponding official raw GitHub URLs. Java configuration and Prometheus API pages resolve to the intended sections. OTLP and Collector examples are explicitly labeled fragments; receiver/exporter definitions and test substitutions are stated."}

## Limitations

- No Java application, Collector, Prometheus, Grafana or trace backend was started; end-to-end retention and UI behavior were not executed.
- YAML parsing and source review validate the fragment but do not constitute Collector binary configuration validation.
- GitHub rendered directory access was restricted in browsing; versioned raw files and the official GitHub tree API were accessible. No full external-link HTTP sweep was claimed.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `6615cf143f80753928fa35e70daefb4cca239496621be78f5d3546142ebd89ed`
