# How to Restore Grafana Alloy Configuration Loading When Experimental Loki WAL Requires a Stability Flag

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Loki, WAL, Troubleshooting

Description: Resolve the Loki WAL stability error after an Alloy upgrade, apply the flag to the actual service, and verify startup separately from static validation.

An Alloy upgrade can expose a configuration error even when the log destination and credentials have not changed. If the failing component is `loki.write` and its WAL is enabled, check the stability setting before investigating network connectivity.

The [Alloy 1.21 release announcement](https://grafana.com/whats-new/2026-10-22-alloy-v121/) identifies this as a breaking change: enabling the Loki write-ahead log now requires `--stability.level=experimental`. The requirement remains present in Alloy 1.22.

## Identify the exact gate

The characteristic error is:

```text
enabling wal requires stability.level flag to be experimental
```

This comes from the [component's configuration check](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/loki/write/write.go), before it creates the WAL consumer. It does not indicate that Loki rejected a request or that a segment is corrupt.

The distinction between component and feature matters. `loki.write` is generally available, while its optional WAL is experimental. The [change that added enforcement](https://github.com/grafana/alloy/pull/7257) checks whether `wal.enabled` is true. A disabled WAL remains accepted at the default stability level.

Find the affected writer, including configuration loaded from multiple files or modules. For example:

```alloy
loki.write "logs" {
  endpoint {
    url = "https://logs.example.com/loki/api/v1/push"
  }
  wal {
    enabled = true
  }
}
```

This is a minimal writer block. Keep your existing authentication and source connections when applying the change. Record the running binary version, component ID, storage path, and effective command-line arguments before editing anything.

## Choose whether to retain the WAL

There are two valid responses, with different operational consequences:

| Requirement | Configuration change |
| --- | --- |
| Continue using the experimental WAL | Keep it enabled and launch Alloy with the experimental stability flag |
| Run only at the default stability level | Remove the WAL block or set `enabled = false` |

Do not disable the WAL merely to make startup green without considering queued logs. Disabling it changes the delivery path; an old WAL backlog is not a queue that the non-WAL client will automatically drain. Preserve storage and plan how to handle that backlog before changing modes.

The [WAL reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.write/#wal) explains that storage is component-specific beneath Alloy's storage path. Keep the same component identity and volume when restoring the writer. Renaming the component or mounting a new empty directory can strand the state you intended to resume.

Experimental access is a process-level permission to use experimental functionality. It does not automatically enable every experimental feature, and it does not make the WAL generally available.

## Apply the flag where Alloy actually starts

For a standalone process using Alloy's Default Engine, the command is:

```bash
alloy run \
  --stability.level=experimental \
  --storage.path=/var/lib/alloy/data \
  /etc/alloy/config.alloy
```

Use your existing writable storage path. Do not launch a second process against the active service's storage directory to test this command. The [run reference](https://grafana.com/docs/alloy/latest/reference/cli/run/) documents these flags and the difference between an initial configuration failure and a later reload failure.

For the official Linux service packages, edit the service environment file: `/etc/default/alloy` on Debian-based systems, or `/etc/sysconfig/alloy` on Red Hat and SUSE-based systems. Add the flag to the existing `CUSTOM_ARGS` value. If it was empty, it becomes:

```bash
CUSTOM_ARGS="--stability.level=experimental"
```

Preserve any existing arguments. Then restart the service through its service manager:

```bash
sudo systemctl restart alloy
sudo journalctl -u alloy --since '5 minutes ago' --no-pager
```

Changing process arguments requires a restart; reloading only the Alloy configuration does not change them. These instructions follow the [Default Engine Linux service configuration](https://grafana.com/docs/alloy/latest/configure/linux/). Custom service units may obtain arguments elsewhere.

For the official Alloy Helm chart, merge this into your maintained values file:

```yaml
alloy:
  stabilityLevel: experimental
```

The [versioned chart values](https://github.com/grafana/alloy/blob/v1.22.0/operations/helm/charts/alloy/values.yaml) define `alloy.stabilityLevel`. Use this dedicated setting so the rendered command line has a consistent stability level. Apply the values through your normal Helm deployment, and inspect the replacement pod's arguments. Updating only its ConfigMap cannot add a process flag.

## Check startup after validation

Run validation with the same intended stability setting:

```bash
alloy validate --stability.level=experimental /etc/alloy/config.alloy
```

However, a zero exit code is not a complete startup test. The [validator documents its limited checks](https://grafana.com/docs/alloy/latest/reference/cli/validate/). In a focused Alloy 1.22 test, the minimal WAL-enabled writer passed validation both with and without the flag; actual startup enforced the WAL gate. Include a controlled startup check in upgrade testing.

After the production restart, confirm the stability error is gone, the expected writer initialized, and a fresh identifiable log line reaches Loki. Examine replay, permissions, disk availability, and destination errors separately if startup advances to a different failure. Preserve the original WAL while diagnosing those failures; clearing it cannot repair a missing command-line flag.
