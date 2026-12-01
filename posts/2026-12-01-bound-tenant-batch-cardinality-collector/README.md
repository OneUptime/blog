# Bound Tenant Batch Cardinality in the OpenTelemetry Collector

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Batch Processor, Multi-Tenant, Performance

Description: Bound tenant batch groups in the Collector, test lifetime cardinality limits, and account for metadata combinations, idle groups, and memory overhead.

Per-tenant batching creates separate buffers for different tenant metadata. That separation costs memory, and a quiet tenant does not automatically give its slot back.

In **Collector Contrib 0.166.0**, `metadata_cardinality_limit` bounds the distinct metadata combinations admitted by a batch processor over its lifetime. It is not an idle cache size, a request-rate limit, or a reserved quota for each tenant. The [batch processor documentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/README.md) describes the lifetime limit and the background work created for each combination.

## Choose the grouping key deliberately

Use a stable tenant identifier established by trusted ingress. The gateway should authenticate the caller, map it to an authorized tenant, and replace caller-supplied routing metadata. Reject missing, empty, unknown, or ambiguous values before they reach batching.

```mermaid
flowchart LR
    S[Sender] --> G[Gateway verifies and normalizes tenant]
    G --> R[Receiver includes client metadata]
    R --> B{Batch by canonical tenant}
    B --> A[Acme buffer]
    B --> C[Beta buffer]
    A --> E[Exporter]
    C --> E
```

`metadata_keys` reads client request metadata. It does not read resource attributes or automatically copy authentication attributes. With HTTP input, enable `include_metadata` on that receiver. The [headers setter documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/headerssetterextension/README.md) explains preserving selected metadata when an exporter needs it as an outbound header.

Every selected key contributes to the grouping identity:

| Selected metadata | Possible groups in an illustrative workload |
| --- | --- |
| Tenant, with 200 canonical values | 200 |
| Tenant and region, with every tenant using 3 regions | 600 |
| Tenant and a unique request ID | A new group for each request |
| Tenant with absent and empty values allowed | Additional, distinct groups for both cases |

Do not partition on request IDs, timestamps, or rotating bearer tokens. Add another key only when those records genuinely require separate batches. Header names are case-insensitive, but that does not normalize tenant values. The pinned [configuration contract](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/config.go) also treats absent and empty metadata differently and rejects duplicate key names regardless of case.

## Understand what happens at capacity

Once a positive limit is reached, a new combination receives a permanent processor error. Existing combinations remain usable, subject to the rest of the pipeline succeeding. Flushing a buffer does not delete its group, and there is no idle eviction setting.

This failure happens before export. Increasing exporter queue capacity or retry duration cannot create another batch group. Diagnose it as a processor admission failure, rather than evidence that the destination rejected the records.

```mermaid
flowchart TD
    R[Incoming metadata combination] --> K{Group already exists?}
    K -->|Yes| B[Submit to existing buffer]
    K -->|No| L{Positive cardinality limit reached?}
    L -->|No| N[Create group and retain its slot]
    N --> B
    L -->|Yes| E[Return permanent error]
    B --> F[Flush records on size or timeout]
    F --> I[Group remains allocated while idle]
    I --> B
```

In the [0.166.0 implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go), setting the limit to **zero disables this bound**. Use an explicit positive value. The default is 1,000 when metadata grouping is enabled.

If you are comparing batching configurations, exporterhelper's `sending_queue.batch.partition` has separate `cache_size` and `idle_timeout` settings, including eviction behavior. Those settings belong to exporter queue batching and do not change this processor's lifetime limit. See the [pinned exporterhelper documentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

Count groups per processor instance. Reusing a processor configuration in several pipelines creates separate instances with separate state, as documented in the [Collector architecture](https://opentelemetry.io/docs/collector/architecture/#processors). Replicas also maintain their own groups; this setting is not a cluster-wide tenant quota.

## Reproduce the boundary with two slots

Use a fresh local directory and save this as `collector.yaml`. This unauthenticated loopback fixture accepts arbitrary tenant headers solely to exercise grouping; production ingress must enforce the trust boundary above.

```yaml
extensions:
  headers_setter/tenant:
    headers:
      - action: upsert
        key: X-Tenant-ID
        from_context: x-tenant-id

receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
        include_metadata: true

processors:
  batch/tenant:
    metadata_keys: [x-tenant-id]
    metadata_cardinality_limit: 2
    timeout: 300ms
    send_batch_size: 4
    send_batch_max_size: 4

exporters:
  otlp_http/capture:
    endpoint: http://127.0.0.1:24318
    encoding: json
    compression: none
    auth:
      authenticator: headers_setter/tenant
    timeout: 2s
    retry_on_failure:
      enabled: false
    sending_queue:
      enabled: false

service:
  extensions: [headers_setter/tenant]
  telemetry:
    metrics:
      level: detailed
      readers:
        - pull:
            exporter:
              prometheus:
                host: 127.0.0.1
                port: 18888
                without_type_suffix: true
                without_units: true
  pipelines:
    logs:
      receivers: [otlp]
      processors: [batch/tenant]
      exporters: [otlp_http/capture]
```

Save this as `capture.py`, then run `python3 capture.py` in one terminal:

```python
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

class Capture(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_POST(self):
        payload = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        ids = [
            record["body"]["stringValue"]
            for resource in payload["resourceLogs"]
            for scope in resource["scopeLogs"]
            for record in scope["logRecords"]
        ]
        print(json.dumps({"tenant": self.headers.get("X-Tenant-ID"),
                          "ids": ids}), flush=True)
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", "2")
        self.end_headers()
        self.wfile.write(b"{}")

HTTPServer(("127.0.0.1", 24318), Capture).serve_forever()
```

In another terminal, validate and start the pinned Collector:

```bash
otelcol-contrib --version
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml
```

Run this Python sender from a third terminal. It interleaves tenants, waits longer than the flush interval, and tries both a new and an existing group again.

```python
import json
import time
from urllib.error import HTTPError
from urllib.request import ProxyHandler, Request, build_opener

opener = build_opener(ProxyHandler({}))

def send(tenant, label):
    payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": [
        {"body": {"stringValue": label}}
    ]}]}]}
    request = Request(
        "http://127.0.0.1:14318/v1/logs",
        data=json.dumps(payload).encode(),
        headers={"Content-Type": "application/json", "X-Tenant-ID": tenant},
    )
    try:
        with opener.open(request, timeout=3) as response:
            print(label, response.status, response.read().decode())
    except HTTPError as error:
        print(label, error.code, error.read().decode())

for tenant, label in [("acme", "a1"), ("beta", "b1"),
                      ("acme", "a2"), ("gamma", "c1")]:
    send(tenant, label)
time.sleep(1.2)
send("gamma", "c-after-idle")
send("acme", "a-after-idle")
time.sleep(0.6)
```

In the tested 0.166.0 OTLP/HTTP receiver, both Gamma requests returned **HTTP 500**, with code `13` and the message `Permanent error: too many batcher metadata-value combinations`. The [receiver's error mapping](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/internal/errors/errors.go) explains this response. Do not assume permanent processor failures always become HTTP 400, or that waiting for a flush makes this request admissible.

The four accepted record IDs must appear under the correct captured tenant: `a1`, `a2`, and `a-after-idle` under Acme, and `b1` under Beta. Neither Gamma record should appear. Batch envelope counts and arrival order can vary; check record identities and tenant separation instead.

## Monitor retained groups and budget memory

Inspect the local metric:

```bash
curl --noproxy '*' --fail --silent --show-error --max-time 3 \
  http://127.0.0.1:18888/metrics |
  grep '^otelcol_processor_batch_metadata_cardinality{'
```

For this fixture, the series labeled `processor="batch/tenant"` stays at two after flushing. Compare it with the configured limit, receiver refusal counters, and destination arrivals. This is a count of retained combinations, not currently busy tenants. Its definition is in the [processor telemetry metadata](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/metadata.yaml).

The local tests also confirmed that `(acme, us)` and `(acme, eu)` exhausted two slots when region was selected, and that absent and empty tenant headers used separate slots. These were small log fixtures, not a cluster isolation test or a memory benchmark.

For capacity planning, 200 groups times a 512-record target times an assumed 2 KiB of payload per record suggests **200 MiB of payload**. That illustrative calculation is not a RAM ceiling. Whole incoming requests enter buffering before splitting, pending input channels also retain data, and the process needs memory for objects, workers, exporters, and other pipelines. The [batch implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/batchprocessor/batch_processor.go) makes those additional buffers visible. `send_batch_max_size` bounds outgoing item counts, not total resident memory.

Choose a positive limit from the valid metadata combinations expected over the instance's lifetime, including tenant turnover. Measure representative payloads and slow destinations, leave memory headroom, and put a memory limiter before batching. A bounded group count provides neither per-tenant throughput fairness nor dedicated memory reservations. If those guarantees matter, use stronger separation between tenant workloads.

When the limit is reached, fix unbounded or untrusted keys and reassess the legitimate tenant roster. Repeated restarts only reset the symptom; they do not prevent the same metadata from consuming the slots again.
