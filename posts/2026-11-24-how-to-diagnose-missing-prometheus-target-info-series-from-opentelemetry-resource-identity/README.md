# How to Diagnose Missing Prometheus target_info Series from OpenTelemetry Resource Identity

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Prometheus, Troubleshooting

Description: Diagnose missing target_info series by checking OTLP resource identity, metadata generation rules, translated labels, and query timestamps.

Your application counter is visible in Prometheus, but `target_info` returns nothing. Adding more labels to the dashboard query will not fix a series that was never generated. Start by checking the resource that accompanied the metric and the ingestion path that translated it.

This workflow concerns metrics sent to Prometheus's native OTLP/HTTP receiver. A Collector scrape exporter or remote-write exporter performs its own translation, so inspect that component's configuration when using those paths. Record the Prometheus version, the destination, and one application metric that is arriving before changing anything.

## Check whether the query is hiding the series

Use a small test service or an appropriately scoped environment. Query the same Prometheus instance that receives its metrics, rather than a dashboard datasource that might point elsewhere. For an existing local access path:

```bash
curl --fail --silent --show-error --get \
  http://localhost:9090/api/v1/query \
  --data-urlencode 'query=target_info' \
  --data-urlencode 'limit=20'
```

Add your deployment's authentication and TLS options as needed. The response contains the actual labels under `data.result[].metric`; an empty result is different from an HTTP or query error. The limit caps returned series, so it is a quick inspection aid, not an exhaustive fleet inventory. [Prometheus query API](https://prometheus.io/docs/prometheus/latest/querying/api/#instant-queries).

For native OTLP ingestion, `service.name` becomes `job`, with `service.namespace` prepended when present. `service.instance.id` becomes `instance`. For example, a resource with namespace `payments` and name `checkout` produces `job="payments/checkout"`. By default, the original three attribute keys are not also retained as labels on `target_info`. A selector using `service_name="checkout"` can therefore hide a valid series. [OTLP resource mapping](https://prometheus.io/docs/guides/opentelemetry/#including-resource-attributes-at-query-time).

Once you know the actual labels, narrow subsequent queries to that service and instance.

## Inspect the resource, not just metric attributes

Capture one metric export at the application boundary and, if a Collector is present, immediately before its outgoing OTLP exporter. Use an existing diagnostic export path or a temporary, restricted debug output. Check the resource attributes attached to the metric, not attributes on an individual datapoint.

Look for these values:

| Resource attribute | What to establish |
| --- | --- |
| `service.name` | A nonempty name for the emitting service |
| `service.instance.id` | The identity of that particular service instance |
| `service.namespace` | The namespace used when predicting `job` |
| `service.version` or other metadata | Additional information for `target_info` to carry |

Putting `service.name` in `counter.add(..., attributes)` does not place it on the provider's resource. Likewise, seeing a name on traces does not establish that the metrics provider uses the same resource.

Prometheus does not generate `target_info` when both `service.name` and `service.instance.id` are absent. Namespace alone does not satisfy that identity requirement. If the attributes exist at the application but disappear downstream, inspect resource processors and transformations between those checkpoints. [Prometheus OTLP behavior](https://prometheus.io/docs/guides/opentelemetry/).

## Give the metrics provider a real service identity

For a Python application already using the OpenTelemetry SDK, this resource-construction fragment belongs in its telemetry startup code:

```python
from uuid import uuid4
from opentelemetry.sdk.resources import Resource

resource = Resource.create({
    "service.name": "checkout",
    "service.namespace": "payments",
    "service.instance.id": str(uuid4()),
    "service.version": "3.7.0",
})
```

Pass `resource=resource` when constructing the application's existing `MeterProvider`; retain its metric readers and exporters. Generate the ID once for that running instance, not on every collection or request. Use your actual release version. This is an integration fragment, not a complete exporting application. [Python resource configuration](https://opentelemetry-python.readthedocs.io/en/latest/sdk/resources.html).

Service instances sharing a service name and namespace need distinct instance IDs. Do not stamp the Collector's own ID onto unrelated applications passing through it: assign identity at the source, or through a mechanism that can unambiguously identify that source. [Service identity conventions](https://opentelemetry.io/docs/specs/semconv/resource/service/).

## Recognize an identity-only resource

There is another case to check before declaring ingestion broken. The Prometheus translator omits `target_info` when the resource contains only the three identifying attributes and `keep_identifying_resource_attributes` is disabled: after translating identity to `job` and `instance`, there is no additional resource metadata to carry. See the [current translator implementation](https://github.com/prometheus/prometheus/blob/main/storage/remote/otlptranslator/prometheusremotewrite/helper.go). Older behavior differs: the [v3.5.0 implementation](https://github.com/prometheus/prometheus/blob/v3.5.0/storage/remote/otlptranslator/prometheusremotewrite/helper.go) skips identity-only resources even when that retention option is enabled.

Inspect your deployed version when behavior differs. Do not invent meaningless metadata just to force an info series. Keep useful metadata such as the real service version, or evaluate the documented `otlp.keep_identifying_resource_attributes` option if retaining identity fields is itself useful. Ordinary application metrics can still contain their identifying labels without a separate info series. [OTLP configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/).

## Verify at the export time

After correcting the resource, emit another metric and inspect both it and `target_info` with the expected `job` and `instance`. If testing an older export, add `--data-urlencode 'time=2026-11-24T09:00:00Z'` to the query command, replacing the timestamp with the actual test time.

An instant query normally uses the current time. Samples outside the lookback window, five minutes by default, do not appear as current values; stale series also disappear from instant results. A missing result now does not prove the series never existed. [Query staleness and lookback](https://prometheus.io/docs/prometheus/latest/querying/basics/#staleness).

Keep the before-and-after resource snapshot, export timestamp, and returned labels together. Those three observations distinguish a resource-identity problem from an incorrect selector or a stopped export without making unrelated changes to the metrics pipeline.
