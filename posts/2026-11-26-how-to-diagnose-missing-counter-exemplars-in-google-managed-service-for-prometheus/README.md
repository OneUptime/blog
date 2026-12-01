# How to Diagnose Missing Counter Exemplars in Google Managed Service for Prometheus

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: GCP, Prometheus, Exemplars, Troubleshooting, Observability

Description: Diagnose unsupported counter exemplar ingestion in Google Managed Service for Prometheus using OpenMetrics inspection, a histogram control, and direct API queries.

A request counter can arrive in Google Managed Service for Prometheus while its trace exemplars disappear. Before changing sampling or Grafana settings, check the metric type: Google's service ingests exemplars attached to histograms, but does not ingest counter exemplars. Histograms become Cloud Monitoring distributions; non-distribution metrics have no exemplar support. This limitation is documented in Google's [Prometheus exemplar guide](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/exemplars).

The useful diagnostic is to compare a counter and a histogram from the same request and collection path. That comparison separates an unsupported metric type from a pipeline that loses every exemplar.

## Confirm what the application exposes

Inspect the application's actual metrics response, requesting OpenMetrics explicitly. Replace the address with your target or a local port-forward:

```bash
curl -fsS -D /tmp/exemplar-headers.txt \
  -H 'Accept: application/openmetrics-text; version=1.0.0' \
  http://localhost:8000/metrics > /tmp/exemplar-metrics.txt

cat /tmp/exemplar-headers.txt
rg '(^# TYPE|trace_id|# EOF)' /tmp/exemplar-metrics.txt
```

Check the response content type, metric family type, and exemplar annotations after sample values. A normal counter sample without an annotation establishes only that the counter exists.

The [Python client supports exemplars on both counters and histograms](https://prometheus.github.io/client_python/instrumenting/exemplars/), but renders them only in OpenMetrics output. Client support therefore doesn't establish backend support. This standalone fixture prints both forms using one synthetic trace ID:

```python
from prometheus_client import CollectorRegistry, Counter, Histogram
from prometheus_client.openmetrics.exposition import generate_latest

registry = CollectorRegistry()
requests = Counter(
    "checkout_requests_total", "Completed checkout requests",
    registry=registry,
)
latency = Histogram(
    "checkout_duration_seconds", "Completed checkout duration",
    buckets=[0.1, 0.5, 1.0], registry=registry,
)
context = {"trace_id": "4bf92f3577b34da6a3ce929d0e0e4736"}
requests.inc(exemplar=context)
latency.observe(0.32, exemplar=context)
print(generate_latest(registry).decode(), end="")
```

The output should attach an exemplar to `checkout_requests_total` and to the histogram's `le="0.5"` bucket. This fixture neither serves HTTP nor exports a trace. For an end-to-end comparison, instrument a real request in your existing application, expose its registry through the existing metrics endpoint, and use the actual trace context. Save the observation time and trace ID.

## Compare collection behavior

With Google's managed collection, exemplar ingestion is enabled automatically. Google's self-deployed collection instructions require this server flag:

```text
--enable-feature=exemplar-storage
```

Check the effective arguments of the running collector when using self-deployed collection. Enabling collection does not extend support to counter exemplars. See Google's [ingestion requirements](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/exemplars#prom-exemplars-enable).

Use a fresh histogram observation as the control. If its exemplar is missing too, inspect format negotiation and any intermediate Collector or exporter. Keep both instruments on the same scrape target while diagnosing; comparing different services introduces unrelated configuration differences.

## Query the managed backend directly

Query Google's endpoint rather than a local Prometheus server. The project in the URL is the **scoping project** that determines which projects' metrics are visible. The API uses OAuth2 authentication and supports `query_exemplars`. See the [query endpoint documentation](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/query-api-ui#api-prometheus).

Replace the project, selector, and UTC window with your real values. Run with an authenticated `gcloud` identity that can read the relevant metrics:

```bash
SCOPING_PROJECT_ID='your-scoping-project'
START='2026-11-26T10:00:00Z'
END='2026-11-26T10:10:00Z'

curl -fsS --get \
  "https://monitoring.googleapis.com/v1/projects/${SCOPING_PROJECT_ID}/location/global/prometheus/api/v1/query_exemplars" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  --data-urlencode 'query=checkout_duration_seconds_bucket' \
  --data-urlencode "start=${START}" \
  --data-urlencode "end=${END}"
```

The [API reference](https://docs.cloud.google.com/monitoring/api/ref_v3/rest/v1/projects.location.prometheus.api.v1/query_exemplars) defines these query and time-range parameters. Narrow the selector with the target's labels when multiple instances export this metric. Repeat with `query=checkout_requests_total`.

Interpret the comparison carefully:

| Observation | Next step |
| --- | --- |
| Neither instrument exposes an exemplar | Investigate instrumentation and exposition first. |
| Both expose exemplars; only the histogram returns one remotely | This matches Google's documented type restriction. |
| Neither returns a remote exemplar | Check the time window, metrics scope, collection path, and histogram ingestion. |
| Histogram exemplar returns but its link fails | Investigate trace lookup and dashboard linking separately. |

## Preserve the counter's meaning

Keep the counter for request totals and rate alerts. Attach exemplars to a useful companion histogram, such as latency or response size. A histogram's `_count` can also provide request rates if every relevant request records exactly one observation; the [Prometheus histogram guidance](https://prometheus.io/docs/practices/histograms/#count-and-sum-of-observations) explains that relationship. A histogram that excludes failures cannot replace a counter that includes them.

Do not change the counter's type declaration or rename it to look like a histogram. A histogram needs actual observations and bucket counts. Choose boundaries around meaningful latency thresholds, accounting for the additional bucket series.

For Cloud Trace links, include `project_id`, `trace_id`, and `span_id` on the histogram exemplar as described in Google's [Cloud Trace integration](https://docs.cloud.google.com/stackdriver/docs/managed-prometheus/exemplars#trace-compatibility). Use the project containing the trace. These labels enable navigation; they cannot make a counter exemplar ingestible. Verify the referenced trace exists before treating a broken link as another metrics ingestion failure.
