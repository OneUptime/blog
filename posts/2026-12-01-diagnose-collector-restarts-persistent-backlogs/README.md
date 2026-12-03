# Diagnose Slow Collector Restarts with Persistent Queue Backlogs

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Persistent Queue, Troubleshooting

Description: Separate Collector database opening, compaction, queue recovery, and backlog delivery using startup logs, profiles, health checks, and a bounded local test.

A persistent queue protects buffered telemetry across some restart scenarios, but a large backlog can also make restarting expensive. Before changing probes or storage settings, identify which operation is taking time. Opening the database, compacting it, restoring queue metadata, and delivering queued requests are different stages.

This walkthrough targets **OpenTelemetry Collector Contrib 0.166.0** with `file_storage` and an exporter sending queue. It preserves existing queue files throughout diagnosis.

## Understand the reported failure

[Upstream issue 52868](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/52868) reports a 5.6 GB queue database on network-attached storage and startup probes terminating attempts after two minutes. The investigation checked Contrib 0.165.0 and bbolt 1.5.0, associating slow opening with reconstruction of bbolt's free-page bookkeeping. The issue remains open as of December 1, 2026. Its reported storage behavior and benchmarks do not establish a restart duration for your volume.

Contrib 0.166.0 still opens bbolt with `NoFreelistSync: true`. When freelist information is not persisted, bbolt reconstructs it during opening. This favors write performance but can add startup work. `fsync: true` controls a separate option, `NoSync`; it does not enable freelist persistence. There is no `freelist_sync` configuration field in this pinned release. [File-storage implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/client.go), [bbolt freelist loading](https://github.com/etcd-io/bbolt/blob/v1.5.0/db.go#L419-L437).

## Separate startup from replay

For this queue, the relevant sequence is:

```mermaid
flowchart TD
    E[Start extensions] --> O[Open component database]
    O --> C[Optional startup compaction]
    C --> M[Load queue metadata and recover dispatched work]
    M --> W[Start queue consumers]
    W --> P[Complete remaining pipeline startup]
    P --> H[Notify legacy health check that pipelines are ready]
    W --> R[Export and retry queued requests asynchronously]
```

An `Extension started.` log for `file_storage` does not prove the queue database has opened. The extension supplies a storage client when the exporter starts its persistent queue. Startup compaction, when enabled, happens **after the initial database open**. [Storage-client startup](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/extension.go).

The default legacy `health_check` behavior in 0.166.0 becomes ready after pipeline startup. It does not wait for the backlog to drain or prove the destination is accepting data. The optional `extension.healthcheck.useComponentStatus` feature gate changes the health implementation, so record whether your distribution enables it. [Service startup sequence](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/service.go), [health-check behavior](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md#backward-compatibility).

## Capture evidence from one restart

Record the exact image version, effective configuration, queue sizer, component IDs, mounted volume, and last known backlog. Keep the exporter ID and storage directory stable: changing them can select a different database and make an old backlog appear to disappear.

For Kubernetes, replace these values with the affected workload's names:

```bash
namespace=observability
pod=otel-collector-0
container=otelcol

kubectl -n "$namespace" logs "$pod" -c "$container" --timestamps \
  > collector-current.log
kubectl -n "$namespace" get pod "$pod" -o json > collector-pod.json
kubectl -n "$namespace" describe pod "$pod" > collector-pod-description.txt
```

If the container restarted, also capture its preceding logs:

```bash
kubectl -n "$namespace" logs "$pod" -c "$container" --previous --timestamps \
  > collector-previous.log

rg 'Starting|Extension started|compaction|metadata|Everything is ready|timeout' \
  collector-current.log
```

Compare process start, storage-related messages, `Loaded queue metadata`, readiness, and the first successful backend delivery. A gap between extension startup and queue metadata loading narrows the investigation, but does not by itself distinguish database opening from compaction.

Collect volume read latency, read throughput, free space, CPU throttling, and memory pressure over the same interval. Low CPU with sustained reads suggests storage work; it does not prove a particular bbolt operation. Queue metrics may be unavailable or uninitialized during startup, so an absent sample is not evidence of an empty queue.

## Use a profile to identify the blocked stage

If profiling is not already configured, add this fragment for a controlled diagnostic restart. Merge it into the existing configuration and retain every existing extension in `service.extensions`:

```yaml
extensions:
  pprof:
    endpoint: 127.0.0.1:1777
service:
  extensions: [file_storage, health_check, pprof]
  telemetry:
    logs:
      level: debug
```

Use the actual IDs if your storage or health extensions have names. The [pprof extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/pprofextension/README.md) exposes Go profiling endpoints. Keep the listener on loopback and access it through a temporary port-forward:

```bash
kubectl -n "$namespace" port-forward "pod/$pod" 1777:1777
```

From another terminal, capture goroutine stacks while startup is delayed:

```bash
curl --fail --silent 'http://127.0.0.1:1777/debug/pprof/goroutine?debug=2' \
  > collector-goroutines.txt
rg -n 'bbolt|freelist|Compact|persistentQueue|flock' collector-goroutines.txt
```

| Evidence | Likely stage | Next check |
| --- | --- | --- |
| `bbolt.Open` with file-lock waiting | Database ownership or lock contention | Confirm another process is not using the same component database |
| Freelist/page traversal in stacks, with storage reads | Database opening | Compare storage latency and cache conditions using a consistent offline copy |
| Compaction stacks and start (`debug`) / finish (`info`) messages | Startup compaction | Inspect temporary-space availability and compaction duration |
| Queue metadata or dispatched-item recovery messages | Queue initialization | Check metadata errors and recovery progress |
| Ready endpoint, backlog, and exporter retries | Delivery after startup | Investigate destination availability, throttling, and export throughput |

The storage `timeout` limits **waiting for the file lock**, not total database opening or replay time. Raising it will not accelerate a page scan. Similarly, `compaction.on_start: false` can remove compaction work from startup, but cannot bypass the initial database open. [Storage settings](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/storage/filestorage/README.md).

## Stop probes from repeatedly interrupting recovery

A startup probe suppresses liveness and readiness probes until startup succeeds. Once its failure threshold is reached, Kubernetes terminates the container and applies its restart policy. A readiness failure alone does not restart it. [Kubernetes probe documentation](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/).

```mermaid
flowchart LR
    R[Restart with backlog] --> O[Open and initialize storage]
    O --> T{Startup allowance exhausted?}
    T -->|Yes| K[Kubelet restarts container]
    K --> R
    T -->|No, startup completes| H[Ready for traffic]
    H --> D[Monitor backlog delivery separately]
```

Set the allowance from measured startup under representative backlog and storage conditions. This container fragment illustrates a nominal ten-minute allowance; it is not a recommended universal limit:

```yaml
startupProbe:
  httpGet:
    path: /
    port: 13133
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 60
readinessProbe:
  httpGet:
    path: /
    port: 13133
  periodSeconds: 5
```

The health listener must be reachable from the kubelet at that port. A longer allowance provides time to recover; it does not improve storage performance. Avoid restarting a process that is making measured progress merely because its queue has not drained.

## Verify changes with a bounded backlog

We tested disposable 20-request queues on Contrib 0.166.0. A deliberate lock conflict kept the second Collector's health endpoint at HTTP 503; its profile showed `bbolt.Open` and lock waiting, then it exited at the configured lock timeout.

Separately, after stopping the queue owner, we copied its small database and restarted the copies with startup compaction disabled and enabled. Both became healthy with all 20 requests still queued against an unavailable backend. After backend recovery, both delivered all 20 expected unique record IDs and drained to zero. The compaction-enabled logs showed compaction before queue metadata loading.

These checks validate stage ordering and health semantics, not a large-volume recovery time or an exactly-once guarantee. For your workload, measure startup and full-drain time separately on a stopped, consistent copy using representative storage. Run the copied queue in an isolated Collector pointed at a test destination so the drill does not resend telemetry to production. Preserve the original files, and do not treat `recreate: true` or a fresh storage directory as recovery of the original backlog. Confirm delivery by record identity, not just an empty queue or a successful health check.
