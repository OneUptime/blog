# How to Query Kubelet and System Service Logs Through the Kubernetes Node Logs API Without SSH

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Kubelet, Logging, Troubleshooting, Monitoring

Description: Configure Kubernetes 1.36 node log queries, retrieve kubelet and system-service logs through the API server, and troubleshoot filtering, authorization, and platform differences.

---

When a Pod fails before its containers start, `kubectl logs` may have nothing useful to show. The kubelet or container runtime can still have the explanation in its host service logs. Node log queries let an authorized operator retrieve those records through the Kubernetes API server without an SSH session.

The examples below target Kubernetes 1.36 and Linux nodes using journald, with UTC configured for the node and kubelet process environment. `NodeLogQuery` became stable and locked on in 1.36, according to the [versioned feature definitions](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go). The kubelet configuration and the node's logging backend still determine whether a query works.

## Enable the kubelet query handler

Merge these settings into the node's existing kubelet configuration through the mechanism that owns it. This is a configuration fragment, not a replacement for the rest of your node configuration:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
enableDebuggingHandlers: true
enableSystemLogHandler: true
enableSystemLogQuery: true
```

In the pinned 1.36 configuration, `enableSystemLogHandler` defaults to true while `enableSystemLogQuery` defaults to false. The [configuration API source](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go) documents both settings, and the [server implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/server/server.go) installs the log handler under `enableDebuggingHandlers`. Feature graduation alone does not enable service queries.

Roll out the configuration and restart kubelet using your node-management process. A managed service may control these settings. Check the effective configuration on the target node after the change:

```bash
NODE=worker-01
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/configz" |
  jq '.kubeletconfig | {enableDebuggingHandlers,
      enableSystemLogHandler, enableSystemLogQuery}'
```

This path requires authorization to use the API server's node proxy. Treat `get` on `nodes/proxy` as privileged access: it also exposes kubelet APIs capable of executing container commands. It is not a logs-only permission. Use an existing approved operator role and review the [kubelet authorization guidance](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/) when arranging access.

## Start with one service

Fetch a bounded set of recent kubelet journal entries:

```bash
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/logs/?query=kubelet&tailLines=200"
```

The trailing `/logs/` path and the `query` parameter select service-query mode. The response is plain text. Use the short service name `kubelet`; the 1.36 Linux discovery code checks for that name plus `.service`. Passing `kubelet.service` can cause discovery to miss the native journal and try file fallback instead. Substitute `containerd` when that is the runtime's actual systemd service name.

The [Linux backend](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/kubelet_server_journal_linux.go) builds a `journalctl` invocation. It does not retrieve a container's stdout through the Pod log API, so first identify which host service recorded the failure.

## Query a time window and multiple services

Repeat `query` to include multiple services. Use a URL encoder for timestamps and patterns so characters such as `|`, spaces, and `+` retain their intended values. Replace this example UTC window with the incident interval:

```bash
LOG_QUERY=$(python3 - <<'PY'
from urllib.parse import urlencode
print(urlencode([
    ("query", "kubelet"),
    ("query", "containerd"),
    ("sinceTime", "2026-11-29T09:00:00Z"),
    ("untilTime", "2026-11-29T09:15:00Z"),
    ("tailLines", "200"),
    ("pattern", "error|failed"),
]))
PY
)
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/logs/?${LOG_QUERY}"
```

These UTC `Z` timestamps assume the node and kubelet environment use UTC. The pinned backend formats timestamps into journalctl arguments without retaining their timezone suffix. [Systemd interprets zone-free timestamps in the current timezone](https://www.freedesktop.org/software/systemd/man/256/systemd.time.html), so the window can shift on a non-UTC node despite the original `Z`. Confirm the timezone, or use a bounded tail query and filter the returned timestamps on the client.

Kubernetes 1.36 accepts at most four service queries, with `tailLines` from zero through 100,000. The query validator rejects malformed timestamps, reversed time windows, unsafe service-name characters, and invalid patterns. These limits come from the [common parser and validator](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/kubelet_server_journal.go).

`pattern` is a regular expression, not a literal substring. Simple expressions such as `error|failed` work for this example; advanced expressions need checking against both kubelet's validation and the node's regex engine. Omitting `tailLines` can return the entire available result, so keep diagnostic queries narrow.

## Inspect an earlier Linux boot

For a failure before the last reboot:

```bash
kubectl get --raw "/api/v1/nodes/${NODE}/proxy/logs/?query=kubelet&boot=-1&tailLines=200"
```

`boot=0` selects the current boot; negative values select earlier boots. A positive value is rejected. Previous-boot output depends on the node retaining those journal records. This is a finite retrieval operation, not a live `kubectl logs --follow` stream.

## Recognize backend and platform differences

On Linux, kubelet checks whether the requested service appears in journald. If discovery fails, it tries known log-file locations under `/var/log`, such as the service name, its `.log` variant, and a service subdirectory. A service name therefore does not guarantee that the result came from the journal.

Service filters are not applied to file fallback. With options present, a query that resolves to files can return a diagnostic asking for a request without options. Removing the options may retrieve the full file; do that only when its size and contents are appropriate for the diagnostic session. Explicit file queries also cannot be combined with these service options.

Windows uses the Application event log through PowerShell `Get-WinEvent`, with service/provider names appropriate to that node. `boot` is unsupported, and pattern handling uses the Windows backend rather than Linux journalctl's regex engine. The [Windows implementation](https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/kubelet_server_journal_windows.go) is a separate path; Linux service names and journal behavior should not be assumed to transfer.

## Diagnose an empty or unsuccessful response

Check the failure at the layer where it occurs:

- **Forbidden:** verify authorization for the node proxy and the API server's kubelet connection.
- **Disabled endpoint or static-file behavior:** inspect the effective kubelet settings, including the query flag and debugging handlers.
- **Bad or unacceptable request:** check parameter spelling, RFC3339 times, service names, option ranges, and the `/logs/` path.
- **Successful HTTP response without expected records:** read the body for command errors or fallback diagnostics, then check the service name, logging backend, time window, and retention.

The implementation can write backend errors into an otherwise successful response, so a zero `kubectl` exit status alone does not establish that useful logs were retrieved. Verify actual service entries and timestamps. The API server must also be able to reach the kubelet; this route cannot recover logs from an unreachable node by itself.

The final examples were checked with native URL parsing, query validation, Linux command-argument generation, and typed kubelet-configuration decoding from pinned 1.36 sources. No live API request, kubelet restart, journalctl execution, Windows event-log query, or authorization change was performed.
