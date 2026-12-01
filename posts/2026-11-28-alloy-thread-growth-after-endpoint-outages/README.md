# How to Investigate Grafana Alloy Thread Growth After Prometheus or Loki Endpoint Outages

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Prometheus, Loki, Troubleshooting

Description: Separate operating-system threads from goroutines, capture profiles during endpoint failures, and correlate Alloy resource growth with retries and recovery.

An endpoint outage can leave Alloy with more threads than it had before the incident. A high count alone does not establish a leak. The useful question is whether resources keep accumulating after delivery and workload return to their baseline.

[Issue 7019](https://github.com/grafana/alloy/issues/7019) reports this behavior on Alloy 1.18.1 and Rocky Linux. The discussion also contains an unsuccessful reproduction. Treat it as an investigation lead, not proof that every current release has the same defect or that a particular upgrade fixes it.

## Establish what is growing

On a Linux installation managed by the official `alloy` systemd service:

```bash
set -e
alloy_pid=$(systemctl show alloy -p MainPID --value)
test "$alloy_pid" -gt 0
ps -p "$alloy_pid" -o pid,comm,nlwp,rss,pcpu
awk '/^(Name|Pid|Threads|VmRSS|VmSize):/' "/proc/$alloy_pid/status"
```

Run this as an account permitted to inspect the service. For containers, use the correct PID in the namespace being inspected. Do not mix a host PID with a container's `/proc` mount.

`NLWP` and the `Threads` field describe operating-system threads. The [kernel's process-status documentation](https://www.kernel.org/doc/html/latest/filesystems/proc.html) explains those process fields. Go goroutines are separately scheduled units of work; their count is not interchangeable with the OS thread count.

Compare these observations with Alloy's `go_goroutines`, CPU, resident memory, and open-file metrics where available. Alloy 1.22's [Go client implementation](https://github.com/prometheus/client_golang/blob/v1.25.0/prometheus/num_threads.go) derives `go_threads` from `runtime.ThreadCreateProfile(nil)`. Use it as a runtime signal and corroborate it with Linux's live `Threads` field; it is not a goroutine count or a direct read of `/proc`. Check the metric's HELP text and platform support instead of interpreting an absent metric as zero. Record the binary version and process start time so a restart is not mistaken for recovery.

## Capture evidence before restarting

Use Alloy's local HTTP listener, or an existing authenticated/private access path. The following Bash snippet saves a snapshot; set `ALLOY_DIAG_URL` if the listener differs:

```bash
set -euo pipefail
umask 077
alloy_diag_url=${ALLOY_DIAG_URL:-http://127.0.0.1:12345}
alloy_diag_dir=$(mktemp -d "${TMPDIR:-/tmp}/alloy-diag.XXXXXX")

curl --fail --silent --show-error --max-time 15 \
  "$alloy_diag_url/metrics" > "$alloy_diag_dir/metrics.txt"
curl --fail --silent --show-error --max-time 15 \
  "$alloy_diag_url/debug/pprof/goroutine?debug=2" \
  > "$alloy_diag_dir/goroutines.txt"
curl --fail --silent --show-error --max-time 15 \
  "$alloy_diag_url/debug/pprof/threadcreate?debug=1" \
  > "$alloy_diag_dir/threadcreate.txt"
printf '%s\n' "$alloy_diag_dir"
```

Alloy documents these [HTTP diagnostic endpoints](https://grafana.com/docs/alloy/latest/reference/http/). The [profiling run flag](https://grafana.com/docs/alloy/latest/reference/cli/run/), `--server.http.enable-pprof`, must be enabled; it defaults to true. A disabled or inaccessible endpoint needs investigation; it is not an empty profile.

The [Go profile reference](https://pkg.go.dev/runtime/pprof) distinguishes current goroutine stacks from thread-creation stacks. The latter shows where threads were created, not what every live OS thread is currently doing. Save the process-count output and timestamp alongside each snapshot.

Capture a healthy baseline, an outage snapshot, and a recovery snapshot after queues drain. Keep profiles private: stacks, paths, labels, and endpoint information can reveal operational details. Avoid restarting before this evidence exists unless resource pressure requires immediate mitigation.

## Connect growth to the affected writer

Inspect each destination separately. For `prometheus.remote_write`, compare:

- `prometheus_remote_storage_samples_pending`
- `prometheus_remote_storage_samples_retried_total`
- `prometheus_remote_storage_shards` and `prometheus_remote_storage_shards_desired`
- `prometheus_remote_storage_queue_highest_sent_timestamp_seconds`

Check names against your live `/metrics` output. Alloy 1.22 exports `samples_retried_total`, matching its [pinned Prometheus implementation](https://github.com/grafana/prometheus/blob/6ac45be9754c/storage/remote/queue_manager.go); the reference page currently lists `samples_retries_total`. Pending samples count the in-memory shard queues, not every sample still on disk. A stalled highest-sent timestamp helps identify delivery lag. Increasing shard concurrency can increase resource use; a shard is not equivalent to one OS thread.

For `loki.write`, inspect `loki_write_batch_retries_total`, `loki_write_sent_entries_total`, and `loki_write_dropped_entries_total`. Compare counter increases over the incident window and retain their endpoint/component labels. The [Loki writer reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/) documents backoff, request timeout, and retry limits. Retries ending can mean success or exhaustion, so also check sent and dropped entries.

A green component indicator does not prove recent delivery. Verify a known metric and log line at the destination after connectivity returns.

## Reproduce the actual failure mode

Use a staging collector and synthetic input. Hold input volume and configuration stable, then test one destination at a time. Distinguish connection refusal, DNS failure, TLS failure, an HTTP error response, and a server that accepts connections but stops responding. They exercise different paths and timeout behavior.

Compare stack groups across snapshots. Growing populations in the same dial, resolver, transport, or writer code path are more useful than one large total. Repeated identical outage/recovery cycles reveal whether counts settle or accumulate. Record outage duration, request status, proxy behavior, and any configuration reloads.

A quick HTTP 503 test cannot establish behavior under a long network blackhole. Likewise, reproducing retries on macOS does not reproduce a Linux thread-growth report. Match the affected environment before drawing that conclusion.

## Recover while preserving the diagnosis

Restore the endpoint and verify backlog progress before changing collector limits. Avoid blindly increasing queue capacity or concurrency; those changes can increase memory and obscure the original behavior. Reducing retry limits can discard telemetry rather than solve a resource problem.

If a controlled restart is necessary, capture evidence first and retain the existing storage path. Record the delivery gap and whether it recurs. Report the exact Alloy version, operating system, minimal configuration, failure mode, three snapshots, and repeated-cycle results. That gives maintainers enough information to distinguish expected workload changes from a reproducible resource-retention defect.
