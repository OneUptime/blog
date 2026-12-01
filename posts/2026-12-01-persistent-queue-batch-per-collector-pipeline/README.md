# Give Each Collector Pipeline Its Own Persistent queue_batch Processor

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Persistent Queue, Reliability

Description: Configure separate persistent queue_batch processors, avoid storage identity collisions, and verify pipeline-specific recovery after a Collector process restart.

Two Collector pipelines can have separate processor instances and still collide on the same storage file. The distinction is between sharing a processor configuration and sharing the identifier used to open persistent state.

For Collector Contrib **0.166.0**, give each pipeline a distinct `queue_batch` component ID. Those processors can use one `file_storage` extension; separate extension directories are not required simply to give the queues different identities.

## Why reusing one processor ID can fail

The Collector creates a processor instance for each pipeline that references its configuration. However, in this release, `queue_batch` passes its component ID into exporterhelper. The persistent queue identifies its storage using that ID and the signal type. The pipeline name is not added to that identity. [Processor sharing](https://opentelemetry.io/docs/collector/architecture/), [queue_batch implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/queuebatchprocessor/processor.go), [persistent queue implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/persistent_queue.go).

Consequently, referencing `queue_batch/shared` from both `logs/alpha` and `logs/beta`, with the same storage extension, makes two instances try to open the same database. This reproduces the upstream [same-processor storage collision](https://github.com/open-telemetry/opentelemetry-collector/issues/16398).

```mermaid
flowchart LR
    C[queue_batch/shared configuration] --> A[Instance in logs/alpha]
    C --> B[Instance in logs/beta]
    A --> D[Same component ID and logs signal]
    B --> D
    D --> F[Competing access to one database]
```

Changing only the pipeline names does not repair this collision. Use `queue_batch/alpha` and `queue_batch/beta`, and keep those IDs stable across restarts.

## Verify the binary before adding storage

This example was tested with the official Contrib 0.166.0 executable, whose component inventory includes both `queue_batch` and `file_storage`. Check your own binary rather than assuming every distribution includes both:

```bash
otelcol-contrib --version
otelcol-contrib components
```

The processor is beta for logs, metrics, and traces in this release. Its `storage` setting belongs directly under the processor configuration, and persistent storage requires `wait_for_result: false`. [Pinned processor documentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/processor/queuebatchprocessor/README.md).

## Configure separate queues with one storage extension

Create disposable state for the local exercise:

```bash
export QUEUE_BATCH_STATE="$(mktemp -d /tmp/queue-batch-drill.XXXXXX)"
```

Save the following as `collector.yaml`. The two receivers represent independent log streams. All network endpoints are loopback addresses, and the small batch sizes make replay easy to inspect.

```yaml
extensions:
  file_storage/queues:
    directory: ${env:QUEUE_BATCH_STATE}
    create_directory: true
    fsync: true

receivers:
  otlp/alpha:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
  otlp/beta:
    protocols:
      http:
        endpoint: 127.0.0.1:14319

processors:
  queue_batch/alpha:
    storage: file_storage/queues
    sizer: requests
    queue_size: 100
    num_consumers: 1
    wait_for_result: false
    block_on_overflow: false
    batch:
      sizer: items
      min_size: 1
      max_size: 2
      flush_timeout: 200ms
  queue_batch/beta:
    storage: file_storage/queues
    sizer: requests
    queue_size: 100
    num_consumers: 1
    wait_for_result: false
    block_on_overflow: false
    batch:
      sizer: items
      min_size: 1
      max_size: 2
      flush_timeout: 200ms

exporters:
  otlp_http/alpha:
    endpoint: http://127.0.0.1:24318/alpha
    encoding: json
    compression: none
    sending_queue:
      enabled: false
    retry_on_failure:
      initial_interval: 100ms
      max_interval: 300ms
      max_elapsed_time: 0s
  otlp_http/beta:
    endpoint: http://127.0.0.1:24318/beta
    encoding: json
    compression: none
    sending_queue:
      enabled: false
    retry_on_failure:
      initial_interval: 100ms
      max_interval: 300ms
      max_elapsed_time: 0s

service:
  extensions: [file_storage/queues]
  pipelines:
    logs/alpha:
      receivers: [otlp/alpha]
      processors: [queue_batch/alpha]
      exporters: [otlp_http/alpha]
    logs/beta:
      receivers: [otlp/beta]
      processors: [queue_batch/beta]
      exporters: [otlp_http/beta]
```

Each queue admits up to 100 request units; that is not a 100-record or byte limit. The batcher separately counts log records. `fsync: true` requests synchronization after database writes, trading performance for stronger write durability. It does not protect against losing the storage device. [File storage settings](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md).

```mermaid
flowchart LR
    A[Alpha receiver] --> QA[queue_batch/alpha]
    B[Beta receiver] --> QB[queue_batch/beta]
    subgraph S[One file_storage extension]
        DA[(Alpha queue database)]
        DB[(Beta queue database)]
    end
    QA --> DA --> EA[Alpha exporter]
    QB --> DB --> EB[Beta exporter]
```

The exporter queues are disabled deliberately. Otherwise, a downstream in-memory queue could accept the records, letting the processor's persistent queue finish its work before the backend receives them. Here, exporter retries keep transient failures in progress. Unlimited retries are a lab choice; production still needs a bounded capacity and outage policy. Permanent errors can end processing despite persistence. [Exporter queue and retry behavior](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

## Test startup and replay separately

Keep port `24318` without a listener initially. Validate and start only this disposable Collector:

```bash
otelcol-contrib validate --config collector.yaml
otelcol-contrib --config collector.yaml > collector-drill.log 2>&1 &
COLLECTOR_DRILL_PID=$!
```

Wait for successful startup in the log. Validation alone does not open every runtime resource: the shared-ID collision passed validation but failed at startup in the test.

Send five identifiable records to each pipeline:

```python
import json
import time
import urllib.request

for name, port in [("alpha", 14318), ("beta", 14319)]:
    records = [
        {"timeUnixNano": str(time.time_ns()),
         "body": {"stringValue": f"{name}-{i}"}}
        for i in range(5)
    ]
    body = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
    request = urllib.request.Request(
        f"http://127.0.0.1:{port}/v1/logs",
        data=json.dumps(body).encode(),
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(request, timeout=5) as response:
        print(name, response.status, response.read().decode())
```

Require successful admission responses with no rejected records. Confirm exporter retry activity and that two queue database files exist under `$QUEUE_BATCH_STATE`. Then force-stop only the process started above:

```bash
kill -KILL "$COLLECTOR_DRILL_PID"
wait "$COLLECTOR_DRILL_PID" || true
```

In another terminal, start this local success receiver:

```python
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

class Sink(BaseHTTPRequestHandler):
    def do_POST(self):
        data = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        records = [
            record["body"]["stringValue"]
            for resource in data.get("resourceLogs", [])
            for scope in resource.get("scopeLogs", [])
            for record in scope.get("logRecords", [])
        ]
        print(self.path, records, flush=True)
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.end_headers()
        self.wfile.write(b"{}")

HTTPServer(("127.0.0.1", 24318), Sink).serve_forever()
```

Restart the Collector from the original shell, preserving the environment variable and configuration:

```bash
otelcol-contrib --config collector.yaml
```

The receiver should report `alpha-0` through `alpha-4` on `/alpha/v1/logs`, and the corresponding beta records on `/beta/v1/logs`. Check record identities and destinations, not just whether queue files exist.

| Local 0.166.0 check | Observed result |
| --- | --- |
| Same processor ID in two log pipelines | Validation passed; startup failed with a storage-lock timeout |
| Distinct processor IDs, shared storage extension | Started with two database files |
| Forced process stop with both backlogs pending | All ten records replayed to their intended paths after restart |
| Persistent storage with `wait_for_result: true` | Rejected during validation |

The automated recovery check used a backend returning HTTP 503 before the stop and HTTP 200 afterward. It observed each record once; that is not an exactly-once guarantee. A crash after backend acceptance but before local completion can cause replay. This exercise tests process restart, not power-loss resilience.

## Preserve identity and storage in deployment

Retain component IDs, signal types, and the storage location when restarting with a backlog. Renaming `queue_batch/alpha` creates a different storage identity; it does not migrate the old queue. Drain and plan state changes explicitly.

Replace the temporary directory with persistent storage and give each Collector replica its own storage ownership. Separate queue databases still share the process, filesystem, disk capacity, and failure domain. Monitor queue pressure and storage errors, and verify restart recovery after configuration or version changes.
