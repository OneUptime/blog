# Diagnose a Stalled Collector Queue When Health Checks Pass

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Troubleshooting, Reliability

Description: Diagnose a Collector queue that stops delivering while health checks pass, using fresh metrics, bounded profiles, backend evidence, and identifiable canaries.

A Collector can return HTTP 200 from its health endpoint while an exporter delivers nothing. Before restarting it, establish whether requests are retrying, the backlog is draining slowly, or a worker has stopped making progress.

This walkthrough targets **Collector Contrib 0.166.0**. Its `health_check` extension uses legacy Ready/NotReady behavior by default; `extension.healthcheck.useComponentStatus` changes that behavior. Neither an HTTP response nor a component status event proves that a particular record reached your backend. The documentation also warns against relying on `check_collector_pipeline`. See the [pinned health-check documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md).

## Identify the exporter and the missing progress

Record the binary version, distribution, active feature gates, exporter ID, signal, and last confirmed backend arrival. Compare one Collector instance at a time. Another replica or another exporter can keep aggregate throughput looking healthy.

```mermaid
flowchart LR
    A[Receiver accepts data] --> Q[Sending queue]
    Q --> W[Consumer and exporter retries]
    W --> B[Backend accepts records]
    H[Health endpoint] --> L[Collector lifecycle status]
    M[Independent observer] --> H
    M --> Q
    M --> W
    M --> B
```

A flat queue gauge is ambiguous: arrivals can match departures. A falling gauge is also insufficient because terminal failures release capacity. In the pinned memory queue, capacity remains charged while work is in flight, until completion; it is not just a count of requests waiting for a consumer. Check the [queue implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/memory_queue.go).

| Fresh observations for the affected exporter | Interpretation to investigate |
| --- | --- |
| Sent counter rises and canaries arrive; queue remains flat | Processing continues, possibly at the arrival rate |
| Sent counter rises while the queue decreases | Backlog is draining |
| Queue stays nonempty; retry logs or backend attempts continue | Backend failure, timeout, throttling, or retry backoff |
| Queue reaches capacity; enqueue failures rise | Check for new offers rejected at capacity |
| No delivery, no new backend attempts, repeated blocked stacks | Suspected local stall; investigate the wait and version |
| Health responds but the metrics request times out | Observation itself failed; backlog is unknown |

With `block_on_overflow: true`, full queues can instead block upstream callers. Receiver timeouts are then another clue. These options are documented in [exporterhelper](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md).

With `wait_for_result: true`, downstream export errors can also increment enqueue-failure counters after successful admission. Inspect the returned error before attributing a counter increase to queue saturation. [Queue-offer instrumentation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/queue/obs_queue.go).

## Collect evidence without depending on the affected pipeline

Prepare direct metrics and profiling access before an incident. Merge this fragment into an existing configuration, preserving its pipelines and other enabled extensions. These addresses are reachable only from the same network namespace; use an approved local tunnel when necessary.

```yaml
extensions:
  health_check:
    endpoint: 127.0.0.1:13133
  pprof:
    endpoint: 127.0.0.1:1777

service:
  extensions: [health_check, pprof]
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
```

The [internal telemetry documentation](https://opentelemetry.io/docs/collector/internal-telemetry/) describes this metrics configuration. The [pprof extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/README.md) exposes Go diagnostic profiles. Keep those profiles restricted: they can reveal internal operational details.

Validate the merged configuration with the actual deployed binary:

```bash
otelcol-contrib --version
otelcol-contrib validate --config=collector.yaml
```

If profiling was not enabled, capture the already available logs and metrics before any configuration rollout destroys the current process state.

This Bash example collects two snapshots with bounded request times. Failed downloads retain a `.part` suffix, so they cannot masquerade as successful captures.

```bash
observations=$(mktemp -d /tmp/otel-queue-observations.XXXXXX)

collect() {
  local name="$1" url="$2"
  if curl --fail --silent --show-error \
      --connect-timeout 1 --max-time 3 "$url" \
      > "$observations/$name.part"; then
    mv "$observations/$name.part" "$observations/$name"
  else
    printf 'Collection failed: %s\n' "$name" >&2
  fi
}

for sample in 1 2; do
  date -u '+%Y-%m-%dT%H:%M:%SZ' > "$observations/time-$sample.txt"
  collect "health-$sample.json" 'http://127.0.0.1:13133/'
  collect "metrics-$sample.prom" 'http://127.0.0.1:18888/metrics'
  collect "goroutines-$sample.txt" \
    'http://127.0.0.1:1777/debug/pprof/goroutine?debug=2'
  if [ "$sample" = 1 ]; then sleep 5; fi
done
printf 'Evidence: %s\n' "$observations"
```

Five seconds is a sampling example, not a stall threshold. Repeat at an interval appropriate to exporter timeouts, configured retry backoff, and backend ingestion latency. A five-second pause can be normal when the next retry is scheduled thirty seconds away.

## Compare counters, attempts, and actual arrivals

For logs, inspect these series with the affected `exporter` label and Collector instance:

```text
otelcol_exporter_queue_size
otelcol_exporter_queue_capacity
otelcol_exporter_sent_log_records
otelcol_exporter_send_failed_log_records
otelcol_exporter_enqueue_failed_log_records
```

Queue gauges also identify `data_type`; traces and metrics use their corresponding signal counters. Check scrape success and timestamps first. A dashboard showing the last successful value is not evidence of current progress, and a missing series is not automatically zero.

In 0.166.0, exporterhelper's observation wrapper sits **outside** the retry sender. Consequently, `send_failed_log_records` records a final failed processing outcome rather than every unsuccessful HTTP attempt. It can remain zero throughout a retrying outage. Compare Collector retry logs with destination or proxy request evidence. See the [sender construction](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/base_exporter.go) and [retry implementation](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/internal/retry_sender.go).

Send a small, identifiable canary through the affected route, including its normal authentication and tenant routing. Record its run ID and expected record IDs, then query the destination for those exact identities. A receiver acknowledgment only establishes what that pipeline's acknowledgment boundary promises. An unrelated canary route cannot validate the broken exporter, and one delivered canary does not prove every earlier record survived.

## Read profiles as evidence, not a verdict

Repeated goroutine snapshots help locate a wait. Exporter network calls and `retrySender.Send` can explain an ordinary delivery pause. Queue mutex waits deserve investigation when backend attempts also stop. An isolated mutex wait is normal contention; match repeated stacks, elapsed time, and observable progress before identifying a deadlock.

```mermaid
flowchart TD
    A[Health passes but delivery appears stopped] --> B{Current metrics scrape succeeds?}
    B -->|No| C[Bounded profiles and independent backend evidence]
    B -->|Yes| D{Sent deltas or canary arrivals?}
    D -->|Yes| E[Measure throughput and backlog trend]
    D -->|No| F{Retries or backend attempts continue?}
    F -->|Yes| G[Investigate destination failures and retry timing]
    F -->|No| C
    C --> H[Compare repeated stacks with exact version and configuration]
```

There is a useful historical example. [Issue 15700](https://github.com/open-telemetry/opentelemetry-collector/issues/15700) reports a **0.157.0** queue deadlock involving `block_on_overflow: true` and canceled blocked offers. The health endpoint still responded. The held queue mutex blocked reads, completions, offers, and `Size()`, so queue-metric collection could also stall.

That specific bug was fixed in **0.163.0**, according to the [pinned changelog](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/CHANGELOG.md). It is not evidence that the same defect remains in 0.166.0. Use an affected version and matching stacks to establish relevance; other network, storage, or runtime problems can produce similar symptoms.

## Verify recovery before closing the incident

In a bounded loopback test with Contrib 0.166.0, one consumer, and twelve known log records, a backend returning HTTP 503 produced health HTTP 200, queue size twelve, and zero sent or terminal send-failed records. After switching the backend to successful responses delayed by 150 ms each, sent records increased while the queue shrank. Eventually all twelve exact identities arrived and the queue reached zero. This tested retry and recovery behavior, not reproduction of the historical deadlock.

Capture evidence before a controlled restart or upgrade. Account for memory-queue loss and persistent-queue replay semantics; deleting queue files is not a diagnostic step. After recovery, verify fresh scrapes, exporter progress, and destination canaries independently. A green health endpoint alone leaves the original delivery question unanswered.
