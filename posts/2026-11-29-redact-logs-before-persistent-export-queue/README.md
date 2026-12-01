# How to Keep Raw Logs Out of a Persistent Export Queue by Ordering Redaction Before Export

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Logging, Security

Description: Place redaction before the exporter queue, test sanitized replay after a Collector restart, and account for raw copies stored earlier in the logging path.

A persistent exporter queue stores the data that reaches the exporter. If you sanitize logs only at a downstream gateway, an upstream Collector can still write the raw payload to its local queue. Put redaction before the first persistence boundary whose contents must be sanitized.

The Collector's [pipeline architecture](https://opentelemetry.io/docs/collector/architecture/) sends data through processors before exporters. An exporter's sending queue therefore receives the processor output for that pipeline.

```mermaid
flowchart LR
    A[OTLP receiver] --> B[Redaction]
    B --> C[Exporter sending queue]
    C <--> D[Persistent storage]
    C --> E[OTLP destination]
```

This does not erase an application's original log file, an SDK buffer, or a queue in another agent. Draw the whole path before deciding where the first relevant disk write occurs.

## Configure an isolated queue test

The following Collector Contrib v0.166.0 configuration uses synthetic tokens and a local destination. Create a private writable directory first:

```bash
umask 077
mkdir -p queue-state
```

Save this as `queued-redaction.yaml`:

```yaml
extensions:
  file_storage:
    directory: ./queue-state
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  redaction:
    allow_all_keys: true
    blocked_values: ['SECRET_[A-Z]+']
    summary: silent
exporters:
  otlp_http:
    endpoint: http://127.0.0.1:5318
    encoding: json
    compression: none
    retry_on_failure:
      initial_interval: 1s
      max_interval: 5s
      max_elapsed_time: 0s
    sending_queue:
      storage: file_storage
      queue_size: 100
      num_consumers: 1
service:
  extensions: [file_storage]
  pipelines:
    logs:
      receivers: [otlp]
      processors: [redaction]
      exporters: [otlp_http]
```

The [exporter-helper settings](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md) define queue capacity and retries. With the default request-based queue sizing, `100` counts requests rather than individual log records. Unlimited retry duration here makes a small outage experiment easier; it does not create unlimited queue capacity.

The [OTLP HTTP exporter](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/otlphttpexporter/README.md) appends `/v1/logs` to the base endpoint. JSON encoding and disabled compression make the local receiver's captured request easy to inspect.

## Queue one canary while the destination is unavailable

Start the Collector with the destination on port 5318 stopped. Send one synthetic record:

```bash
curl --fail-with-body http://127.0.0.1:4318/v1/logs \
  -H 'Content-Type: application/json' \
  --data-binary '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{
    "body":{"stringValue":"event SECRET_ALPHA"},
    "attributes":[
      {"key":"message","value":{"stringValue":"SECRET_BETA"}},
      {"key":"case","value":{"stringValue":"queue-restart"}}
    ]
  }]}]}]}'
```

Confirm that the exporter is retrying and that the storage directory contains queue state. The successful ingest response does not mean the destination received the event.

Stop the Collector gracefully. Keep the storage directory and the exporter component ID unchanged. Then start a local OTLP HTTP receiver on port 5318 that captures requests and returns a successful OTLP response. Restart the Collector without sending another record.

## Inspect the replayed payload

The destination should receive the queued event with body `event ****`, attribute `message=****`, and the unchanged case marker. Assert that both canaries are absent and that the event actually arrived.

A local v0.166.0 restart fixture confirmed this behavior. The fixture also removed the redaction processor from the restart configuration while sending no new input, demonstrating that the saved queue contained the sanitized data. That is an isolated test technique; keep redaction enabled on a live ingestion path.

Do not rely on searching a binary queue file for plaintext as your only check. Serialization and storage layout can make a text search misleading. Capturing and decoding replayed telemetry verifies the value that the exporter actually delivers.

## Account for policy changes and other copies

Changing a processor does not retroactively run old queued payloads through that processor. If raw data entered the queue before the policy was installed, plan how to handle that retained data separately. Do not assume a restart cleans it.

Check every pipeline that shares the receiver. A second exporter or branch without redaction can persist its own raw copy. If processors reconstruct bodies or copy attributes, place the final sanitization after those operations and before export.

For Kubernetes, mount durable storage if the queue must survive pod replacement, and retain appropriate directory permissions. The [file-storage documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md) explains that ephemeral storage can lose state and that persistent volumes do not guarantee durability. Monitor capacity and enqueue failures: redaction protects payload contents, while queue health determines whether those sanitized events can be delivered.
