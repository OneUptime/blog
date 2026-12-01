# How to Diagnose Grafana Alloy Docker Log Streams That Disconnect Every Refresh Interval

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Docker, Logging, Troubleshooting

Description: Recognize the older HTTP Docker log-stream timeout, verify the Alloy 1.22 fix, and separate remaining disconnects from discovery updates and proxy limits.

A Docker log stream that ends almost exactly every sixty seconds suggests a timer. Before increasing every timeout in the stack, identify which component owns that timer and which Alloy version is running.

This distinction matters in current releases: Alloy 1.22 no longer uses `loki.source.docker.refresh_interval` to time out HTTP log streams. The argument remains accepted for compatibility but has no effect. A configuration copied from an older workaround can therefore mislead the investigation.

## Recognize the historical failure

[Alloy issue 7290](https://github.com/grafana/alloy/issues/7290) reported that version 1.20 used the source's refresh interval as an HTTP client timeout when connecting to Docker through an `http://` or `https://` endpoint. The timeout covered the long-lived response body, so follow-mode log requests ended at that interval.

The characteristic evidence was a body-read deadline error and a stream lifetime that moved when the source interval changed. That is more specific than an isolated reconnect message.

[The merged fix](https://github.com/grafana/alloy/pull/7297) removed the client-wide timeout and made the source argument a deprecated no-op. The [v1.22 implementation](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/loki/source/docker/docker.go) constructs the HTTP client without that timeout and excludes the old argument from its reset decision. Verify the source or release notes for the exact version you deploy instead of assuming an issue's original behavior persists.

## Record the two separate intervals

These similarly named settings have different meanings:

| Component | Current `refresh_interval` behavior |
| --- | --- |
| `discovery.docker` | Polls Docker for the container target list |
| `loki.source.docker` | Deprecated; no effect in Alloy 1.22 |

The [discovery reference](https://grafana.com/docs/alloy/latest/reference/components/discovery/discovery.docker/) still documents its polling interval. Changing discovery frequency does not set a lifetime for every healthy log-follow connection.

A current configuration can omit the obsolete source argument:

```alloy
discovery.docker "local" {
  host             = "unix:///var/run/docker.sock"
  refresh_interval = "30s"
}

loki.source.docker "local" {
  host       = "unix:///var/run/docker.sock"
  targets    = discovery.docker.local.targets
  labels     = { job = "docker", host = "edge-01" }
  forward_to = [loki.write.logs.receiver]
}

loki.write "logs" {
  endpoint {
    url = "https://logs.example.com/loki/api/v1/push"
  }
}
```

Replace the host identity and destination and configure authentication. The example assumes a Linux Docker daemon available through that local socket. A remote daemon requires its actual endpoint and reviewed transport security.

## Correlate the stream with its surroundings

Collect the running Alloy version, Docker endpoint scheme, proxy chain, and a few complete disconnect events. Note the container ID and when each log-follow request started and ended.

Then compare against these possible causes:

- A proxy's idle timeout ends quiet streams but may spare continuously active ones.
- A maximum connection age can end both quiet and active streams at a fixed lifetime.
- Container exit, recreation, or Docker daemon restart can legitimately close the source stream.
- Target removal or relevant configuration changes can stop a tailer.
- A logging driver or Docker API error can prevent the stream from being reopened.

Use the proxy's access/error logs and Docker lifecycle events to distinguish these cases. Do not infer a networking fault solely from a container ID changing: a recreated container is a different target.

The [Docker source reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.docker/) documents its connection configuration and target debugging. Inspect the last error and whether the target is running, then follow the error to the responsible layer.

## Test one stable container

In staging, choose a container that emits a numbered line regularly and stays running. Observe several intervals with no configuration reloads. Record both the original application sequence and the lines received downstream.

Repeat with a quiet period, followed by another line. If only the quiet stream disconnects, examine idle timeouts first. If both disconnect at a fixed lifetime, inspect maximum request or connection durations. Keep authentication, TLS, and routing the same while comparing runs.

On an affected older release, increasing the source refresh interval may only postpone termination. Prefer a tested release containing the fix. The old report's `tcp://` workaround changed the client path; do not mechanically replace an authenticated HTTPS endpoint and assume TLS and HTTP authentication still behave identically.

## Verify continuity after the repair

Preserve Alloy's storage path and component identity through the upgrade. Removing position state changes replay behavior and makes before/after comparisons harder.

A reconnect is not automatically proof of data loss, and an uninterrupted stream is not an exactly-once guarantee. The [current tailer](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/loki/source/docker/tailer.go) resumes using a timestamp stored at second precision. Check repeated and missing sequence numbers around reconnections instead of judging success only by quieter logs.

Finish with a stable target, a quiet interval, and a container recreation. Confirm new lines arrive, expected targets are rediscovered, and remaining disconnects have an identifiable lifecycle or network cause. If version 1.22 still exhibits the old deadline signature, capture the exact binary version and proxy evidence before filing a minimal reproducer.
