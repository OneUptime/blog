# How to Represent Multiple Monitored Hosts with Separate Python MeterProvider Resources

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, Python

Description: Give each remotely monitored host its own Python MeterProvider resource, verify metric attribution in memory, and manage the providers across polling cycles.

A Python monitoring process might collect measurements from several remote machines. If every instrument comes from one `MeterProvider`, those measurements share the provider's resource. Changing a hostname variable between polls does not change the resource attached to an existing instrument.

Use a separate provider for each host when the host is the entity your metrics describe. The resource specification associates every meter's metrics with its provider's resource; resources are immutable descriptions, not a per-measurement argument. [Resource SDK specification](https://opentelemetry.io/docs/specs/otel/resource/sdk/).

## Separate host identity from measurement dimensions

Put the remote machine's identity in `host.id` and `host.name`. Obtain those values from the monitored system or authoritative inventory, following the host semantic conventions. The process doing the collection may run somewhere else. Its local hostname is not a substitute for the remote identity. [Host attributes](https://opentelemetry.io/docs/specs/semconv/resource/host/).

Keep dimensions within a host, such as a queue name, on individual measurements. Giving a data point an attribute named `host.name` does not move that attribute into the resource. Decide which representation your ingestion pipeline and queries expect before implementing the monitor.

The example below uses an application-specific completed-jobs counter. The increments represent newly observed completions, not repeated readings of a lifetime total. The host IDs and names are illustrative inventory entries; replace them with your real identities.

## Build one provider and reader per host

Use an environment with `opentelemetry-sdk` installed. Run this standalone example without resource environment overrides or extra resource detectors configured, so local deployment metadata does not obscure the result. Save it as `multiple_hosts.py`:

```python
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import InMemoryMetricReader
from opentelemetry.sdk.resources import Resource


def create_host_metrics(host_id, host_name):
    resource = Resource.create({
        "service.name": "remote-host-metrics",
        "host.id": host_id,
        "host.name": host_name,
    })
    reader = InMemoryMetricReader()
    provider = MeterProvider(
        resource=resource,
        metric_readers=[reader],
        shutdown_on_exit=False,
    )
    meter = provider.get_meter("example.remote_host_monitor")
    counter = meter.create_counter(
        "example.host.completed_jobs",
        unit="{job}",
        description="Newly observed completed jobs on the monitored host",
    )
    return provider, reader, counter


hosts = {}
try:
    hosts["asset-001"] = create_host_metrics("asset-001", "worker-a")
    hosts["asset-002"] = create_host_metrics("asset-002", "worker-b")

    hosts["asset-001"][2].add(7, {"queue.name": "default"})
    hosts["asset-002"][2].add(11, {"queue.name": "default"})

    observed = {}
    for expected_id, (_, reader, _) in hosts.items():
        data = reader.get_metrics_data()
        assert data is not None
        for resource_metrics in data.resource_metrics:
            host_id = resource_metrics.resource.attributes["host.id"]
            assert host_id == expected_id
            for scope_metrics in resource_metrics.scope_metrics:
                for metric in scope_metrics.metrics:
                    assert metric.name == "example.host.completed_jobs"
                    for point in metric.data.data_points:
                        assert point.attributes["queue.name"] == "default"
                        observed[host_id] = point.value

    assert observed == {"asset-001": 7, "asset-002": 11}
    print(observed)
finally:
    for provider, _, _ in hosts.values():
        provider.shutdown()
```

Run `python multiple_hosts.py`. The expected output is `{'asset-001': 7, 'asset-002': 11}`. Both resources contain the same metric name and queue dimension, yet their measurements remain separate. This tests SDK attribution without a Collector or backend. `InMemoryMetricReader` collects data for inspection; it does not send that data anywhere. [Metric reader API](https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.export.html#opentelemetry.sdk.metrics.export.InMemoryMetricReader).

Notice the explicit `provider.get_meter(...)` call. Do not call `metrics.set_meter_provider(...)` once per host: Python's global provider can only be set once. Instrumentation that obtains the global provider will not automatically select one of these host-specific providers. Pass the intended provider or instruments into your polling code. [Python metrics API](https://opentelemetry-python.readthedocs.io/en/latest/api/metrics.html#opentelemetry.metrics.set_meter_provider).

## Keep providers alive across polling cycles

Treat the `hosts` mapping as a long-lived registry keyed by stable identity. Reuse its instruments on subsequent polls. Creating a new provider for every sample discards aggregation state and adds unnecessary lifecycle work. When a monitored host is permanently removed, stop its polling work, finish outstanding collection/export, and shut down its provider.

For actual delivery, replace each in-memory reader with its own `PeriodicExportingMetricReader` and configured exporter. Each reader belongs to one provider; Python rejects registering the same reader with another provider. Separate exporter instances also make shutdown ownership straightforward. The providers can still send to the same OTLP destination. [Provider API](https://opentelemetry-python.readthedocs.io/en/latest/sdk/metrics.html#opentelemetry.sdk.metrics.MeterProvider), [reader registration implementation](https://opentelemetry-python.readthedocs.io/en/latest/_modules/opentelemetry/sdk/metrics/_internal.html).

A provider per host also means more readers and aggregation state. Measure memory and export activity with your expected inventory size before deploying this pattern across a large fleet.

## Inspect the complete resource before deployment

`Resource.create` includes SDK defaults and configured resource detection. Explicit host values do not remove unrelated attributes supplied by the environment or other detectors. Inspect the entire exported resource for the collector machine's process, container, cloud, or host metadata accidentally attached to remote measurements. Configure this monitoring process's resource inputs accordingly. Keep its own runtime telemetry on a separate resource. [Python resource configuration](https://opentelemetry-python.readthedocs.io/en/latest/sdk/resources.html).

Finally, inspect one sample per host after ingestion. If the in-memory test preserves both hosts but the backend combines them, investigate Collector transformations and the backend's resource-to-label mapping. Provider separation establishes the identities at the SDK boundary; downstream configuration must preserve them.
