# Recover CoreDNS Metrics After a Failed Reload While DNS Queries Still Work

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: CoreDNS, Kubernetes, Prometheus, DNS, Observability

Description: Diagnose why CoreDNS drops :9153/metrics during a failed Corefile reload while DNS stays green, safely recover metrics, and validate Corefiles first.

Your CoreDNS dashboards go blank right after a `Corefile` ConfigMap change. Prometheus reports `Get "http://10.244.0.12:9153/metrics": dial tcp 10.244.0.12:9153: connect: connection refused`, yet every `coredns` Pod is `Running` and `1/1 Ready`, `/health` (`:8080`) and `/ready` (`:8181`) both return `200 OK`, and cluster DNS queries on `:53` keep resolving without a single error. Worse, when you revert the `Corefile` back to the last known-good version and see `[INFO] Reloading complete` in the CoreDNS logs, port `:9153` still refuses every connection.

This is not a Prometheus scrape glitch, and it is not a transient ConfigMap propagation delay. It is a specific interaction between CoreDNS's `reload` plugin, Caddy's in-process restart lifecycle, and the `prometheus` (`plugin/metrics`) listener state machine. Once you understand which reload failures roll back cleanly and which ones permanently latch `:9153` closed until process restart, both triage and safe recovery take minutes.

## Why DNS Queries Keep Working While `:9153/metrics` Dies

CoreDNS inherits its graceful in-process reload loop from [`github.com/coredns/caddy`](https://github.com/coredns/caddy/blob/v1.1.4/caddy.go) (`v1.1.4` pinned in CoreDNS [`v1.15.0`](https://github.com/coredns/coredns/releases/tag/v1.15.0)). When the [`reload`](https://coredns.io/plugins/reload/) plugin detects a SHA512 change in the parsed `Corefile` (polling every `30s` with `15s` jitter by default), it calls `instance.Restart(newCorefile)` in `caddy.go:185-271`.

Inside `Instance.Restart()`, DNS sockets (`:53` UDP/TCP) and auxiliary HTTP servers (`:8080/health`, `:8181/ready`, `:9153/metrics`) are handled completely differently:

- **DNS listeners (`:53`)** are handed off via file descriptor inheritance (`restartFds`, `caddy.go:223-242`). The old DNS listener stays open while the new instance starts; if anything fails, Caddy discards `newInst` and the old DNS server never stops answering queries.
- **Auxiliary HTTP servers (`:8080`, `:8181`, `:9153`)** do not inherit sockets. Instead, `caddy.go:211-216` executes every `OnRestart` callback on the old instance first, which explicitly shuts down `:8080`, `:8181`, and `:9153` before attempting to start the new configuration.

That shutdown-first ordering works fine when a `Corefile` fails early (such as an unknown plugin in `ValidateAndExecuteDirectives`), because Caddy runs `OnRestartFailed` callbacks to re-open `:8080`, `:8181`, and `:9153`.

The blackout happens when the failure occurs inside `metrics.OnStartup()` itself (for example, an invalid `tls` config added in CoreDNS `v1.14.3+`, a bind conflict on the metrics port, a privileged port without `CAP_NET_BIND_SERVICE`, or an unbindable IP). Whenever that failure happens on the same bind address (`:9153`), it latches permanently. Look at how [`plugin/metrics/setup.go`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/metrics/setup.go) (`lines 38-42`), [`plugin/pkg/uniq/uniq.go`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/pkg/uniq/uniq.go) (`lines 51-63`), and [`plugin/metrics/metrics.go`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/metrics/metrics.go) (`lines 203-209`) interact in CoreDNS `v1.15.0` (and older Kubernetes-bundled releases such as `v1.11.3`):

```go
// plugin/pkg/uniq/uniq.go (coredns v1.15.0, lines 51-63)
func (u *U) ForEach() error {
    u.mu.Lock()
    defer u.mu.Unlock()

    for k, v := range u.u {
        if v.state == todo {
            v.f() // <-- return error from m.OnStartup() is discarded!
        }
        v.state = done
        u.u[k] = v
    }
    return nil
}
```

```go
// plugin/metrics/metrics.go (coredns v1.15.0, lines 203-209)
func (m *Metrics) OnRestart() error {
    if !m.lnSetup {
        return nil // <-- returns BEFORE u.Unset(m.Addr) when listener failed!
    }
    u.Unset(m.Addr)
    return m.stopServer()
}
```

Trace what those two functions do together during a reload:

1. `m1.OnRestart()` unsets `":9153"` from the package-global `uniq` map `u` and stops the healthy `:9153` HTTP server.
2. `newInst` registers `u.Set(":9153", m2.OnStartup)` and invokes `u.ForEach()`.
3. `m2.OnStartup()` fails (for instance, invalid `tls` file or `bind: address already in use`), logs `[ERROR]`, leaves `m2.lnSetup = false`, and returns an error.
4. `u.ForEach()` **discards the error**, flips `u.u[":9153"].state = done`, and returns `nil`.
5. Caddy treats the reload as successful: it logs `[INFO] Reloading complete`, swaps to `newInst`, keeps DNS `:53`, `/health`, and `/ready` serving normally, and leaves `coredns_reload_failed_total` at `0`.
6. When you **revert** the `Corefile` back to valid `prometheus :9153` (or send `SIGUSR1`), `m2.OnRestart()` sees `!m2.lnSetup` and returns early **without calling `u.Unset(":9153")`**.
7. The newly created healthy `m3` calls `u.Set(":9153", m3.OnStartup)` (a no-op because `":9153"` is still present in `u`) and `u.ForEach()` skips it because `state == done`.

The result is a permanent latch: `:9153/metrics` refuses connections across every subsequent reload until the CoreDNS process restarts.

```mermaid
sequenceDiagram
    participant R as reload plugin
    participant C as Caddy Instance.Restart
    participant M1 as Old Metrics m1
    participant U as Package Global uniq u
    participant M2 as New Metrics m2
    participant M3 as Reverted Metrics m3

    R->>C: Bad Corefile detected (SHA512 changed)
    C->>M1: OnRestart()
    M1->>U: u.Unset(:9153)
    M1->>M1: stopServer() closes :9153
    C->>M2: OnStartup hook 1
    M2->>U: u.Set(:9153, m2.OnStartup)
    C->>U: OnStartup hook 2 calls u.ForEach()
    U->>M2: m2.OnStartup() returns bind or TLS error
    Note over M2,U: m2.lnSetup stays false, uniq.ForEach discards error and marks state=done
    U-->>C: returns nil (reload treated as success)
    C-->>R: Reloading complete (DNS :53 and /health stay up)

    R->>C: Operator reverts Corefile to valid prometheus :9153
    C->>M2: OnRestart()
    Note over M2: !m2.lnSetup returns nil early, u.Unset(:9153) is skipped
    C->>M3: OnStartup hook 1
    M3->>U: u.Set(:9153, m3.OnStartup) ignored (key exists)
    C->>U: OnStartup hook 2 calls u.ForEach()
    U-->>C: state is already done, m3.OnStartup never runs
    Note over M3: :9153 stays connection refused until pod restart
```

### Upstream Source Behavior Reference

| Component | Pinned Source (`v1.15.0` / `caddy v1.1.4`) | Runtime Behavior | Operational Impact |
| :--- | :--- | :--- | :--- |
| `reload` parse stage | [`plugin/reload/reload.go#L114-L118`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/reload/reload.go#L114-L118) | Calls `caddyfile.Parse()`; on syntax error logs `[WARNING]` and `continue`s | `instance.Restart()` never runs; `coredns_reload_failed_total` stays `0` |
| `reload` metric update | [`plugin/reload/reload.go#L121-L136`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/reload/reload.go#L121-L136) | Updates `sha512sum` and sets `coredns_reload_version_info` to the new SHA512 before checking `Restart()` error | On failed reload, `coredns_reload_version_info` stays on the rejected Corefile hash until the next Corefile change or restart while old DNS config runs |
| `caddy` restart rollback | [`caddy.go#L193-L251`](https://github.com/coredns/caddy/blob/v1.1.4/caddy.go#L193-L251) | Runs `OnRestart`, starts `newInst` with `restartFds`, runs `OnRestartFailed` on error | DNS `:53` keeps serving old config; `/health`, `/ready`, `/metrics` restart if error propagated |
| `uniq.ForEach()` | [`plugin/pkg/uniq/uniq.go#L51-L63`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/pkg/uniq/uniq.go#L51-L63) | Calls `v.f()`, ignores returned `error`, marks key `done`, returns `nil` | `prometheus` startup errors never fail reload or cold boot; DNS and probes stay green while `:9153` dies |
| `Metrics.OnRestart()` | [`plugin/metrics/metrics.go#L203-L209`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/metrics/metrics.go#L203-L209) | Early-returns `nil` if `!m.lnSetup`, skipping `u.Unset(m.Addr)` | Same-address `:9153` failures latch permanently across ConfigMap reverts and `SIGUSR1` |
| `prometheus` default bind | [`plugin/metrics/setup.go#L142`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/metrics/setup.go#L142) | `const defaultAddr = "localhost:9153"` when no address arg is supplied | Bare `prometheus` binds loopback only; in-pod `localhost` works while Prometheus scraping `<podIP>:9153` gets `connection refused` |

## What Breaks vs. What Keeps Working Across Reload Failure Modes

Not every failed reload kills `:9153/metrics`. Live testing against `coredns/coredns:1.15.0` and `coredns/coredns:1.11.3` shows six distinct failure patterns that operators encounter in Kubernetes, each with a different telemetry signature.

```mermaid
flowchart TD
    A["Corefile ConfigMap Updated"] --> B{"caddyfile.Parse() succeeds?"}
    B -- "No (syntax error, unclosed brace)" --> C["Logs WARNING: Corefile parse failed"]
    C --> C1["DNS :53 OK, /health 200, /ready 200, /metrics 200, reload_failed_total = 0"]

    B -- "Yes (SHA512 changed)" --> D["Caddy runs OnRestart: stops :8080, :8181, :9153"]
    D --> E{"Plugin setup() or startServers() fails?"}
    E -- "Yes (unknown plugin, bad bind IP in zone)" --> F["Caddy rolls back and runs OnRestartFailed"]
    F --> F1["DNS :53 OK (old config), /health 200, /ready 200, /metrics 200, reload_failed_total +1"]

    E -- "No" --> G{"metrics.OnStartup() succeeds?"}
    G -- "No (bad TLS path, port collision, bad metrics IP)" --> H["uniq.ForEach() swallows error and marks addr done"]
    H --> H1["DNS :53 OK, /health 200, /ready 200, /metrics CONNECTION REFUSED, reload_failed_total = 0"]
    H1 --> H2{"Failed on same addr (:9153)?"}
    H2 -- "Yes" --> H3["Permanent latch: ConfigMap revert and SIGUSR1 do NOT restore :9153"]
    H2 -- "No (failed on different addr)" --> H4["Reverting Corefile back to :9153 restores /metrics"]

    G -- "Yes" --> I{"Bind address and zone coverage correct?"}
    I -- "Bare prometheus (localhost:9153)" --> I1["DNS :53 OK, PodIP:9153 CONNECTION REFUSED"]
    I -- "Omitted in new custom zone block" --> I2["/metrics 200, but custom zone queries missing from counters"]
    I -- "prometheus :9153 in all blocks" --> I3["All endpoints healthy and scraped"]
```

### Endpoint and Signal Matrix During Corefile Reload Failures

All six cases below were verified empirically against `coredns/coredns:1.15.0` (and cross-checked on `coredns/coredns:1.11.3` for non-TLS cases):

| Failure Mode | DNS `:53` | `/health` `:8080` | `/ready` `:8181` | `/metrics` `:9153` | `coredns_reload_failed_total` | Recovers on ConfigMap Revert? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Syntax error (e.g., unclosed `{`) | Working (old config) | `200 OK` | `200 OK` | `200 OK` | Stays `0` (logs `[WARNING]`) | Yes (reload runs once valid) |
| Invalid plugin or directive (e.g., unknown plugin) | Working (old config) | `200 OK` | `200 OK` | `200 OK` (via `OnRestartFailed`) | Increments (`+1`) | Yes |
| `prometheus` moved to busy port or unbindable IP (e.g., `192.0.2.99:9153`) | Working (new config) | `200 OK` | `200 OK` | `Connection refused` | Stays `0` (logs `[ERROR]`) | Yes (different key in `uniq` map) |
| `prometheus :9153` fails `OnStartup()` on `:9153` (invalid `tls` file or transient `:9153` port grab) | Working (new config) | `200 OK` | `200 OK` | `Connection refused` | Stays `0` (logs `[ERROR]`) | **No** (latched; requires process restart) |
| Bare `prometheus` (port omitted -> `localhost:9153`) | Working (new config) | `200 OK` | `200 OK` | `200 OK` on `127.0.0.1`, `Connection refused` on `<podIP>:9153` | Stays `0` | Yes (restore `prometheus :9153`) |
| New custom server block added without `prometheus :9153` | Working (new config) | `200 OK` | `200 OK` | `200 OK`, missing custom zone metrics | Stays `0` | Yes (add `prometheus :9153` to new block) |

### What This Looks Like in Real CoreDNS Logs

In a live reproduction on `coredns/coredns:1.15.0`, modifying a healthy Corefile to include a broken `prometheus :9153 { tls /etc/coredns/missing-tls.yaml }` block, reverting back to the exact original Corefile, and sending `SIGUSR1` produces the following logs:

```text
.:53
[INFO] plugin/reload: Running configuration SHA512 = 5903e61034320c69fe3fe7e62553b47da4e6dabab8e194d3e4f1b1e751017996233e18b3e508a8fda6e6c227396b80c6e5ebc40a480117c3380d5586bd21f8e3
CoreDNS-1.15.0
linux/amd64, go1.27.3, a6fde3f
[INFO] Reloading
[ERROR] Invalid TLS config: open /etc/coredns/missing-tls.yaml: no such file or directory
[INFO] plugin/reload: Running configuration SHA512 = 93eb18bf1f47eca43d93ee98c0a7a05491590436cf767c3185f06d881c97d2751e7e4137a54255c7dad8d7b2844c34077667286113b122209ba41bd5a727e982
[INFO] Reloading complete
[INFO] Reloading
[INFO] plugin/reload: Running configuration SHA512 = 5903e61034320c69fe3fe7e62553b47da4e6dabab8e194d3e4f1b1e751017996233e18b3e508a8fda6e6c227396b80c6e5ebc40a480117c3380d5586bd21f8e3
[INFO] Reloading complete
[INFO] SIGUSR1: Reloading
[INFO] Reloading
[INFO] Reloading complete
```

Notice how deceptive those last lines are: CoreDNS reported `[INFO] Reloading complete` with the original healthy SHA512 (`5903e610...`) and processed `SIGUSR1` without errors, `/health` and `/ready` returned `200 OK`, UDP DNS queries on `:53` returned `NOERROR`, and yet `:9153/metrics` continued returning `[Errno 111] Connection refused`.

The exact same permanent latch reproduces on CoreDNS `1.11.3` (without TLS) whenever `:9153` hits a bind error during reload (for example, a transient port collision with a sidecar or `hostNetwork` listener):

```text
CoreDNS-1.11.3
linux/amd64, go1.21.11, a6338e9
[INFO] Reloading
[ERROR] plugin/prometheus: Failed to start metrics handler: listen tcp :19153: bind: address already in use
[INFO] plugin/reload: Running configuration SHA512 = 498c1ddcd0ca231bcbb0fd9485f13f5c59923e394e5af86fc19ae37d6b7d9b705f92bf4d273aed6f78b6e2159e7779fcfdc5b3a9ecbe21fd1ae8bade4f23818e
[INFO] Reloading complete
[INFO] Reloading
[INFO] plugin/reload: Running configuration SHA512 = cb7359875a6380bbbac40b93924c875a73e92577e2db4774fbf9a7fc583448eb592ca3892cea0d0ad47523225ad18c1dfc4c946f7cc13b3d96534135af56b7fc
[INFO] Reloading complete
[INFO] SIGUSR1: Reloading
[INFO] Reloading
[INFO] Reloading complete
```

Even after freeing the port, triggering another clean ConfigMap reload, and sending `SIGUSR1`, `:19153/metrics` stayed dead until the container restarted.

One more nuance to watch in CoreDNS `v1.15.0`: when a plugin setup failure triggers a rollback (such as an unknown directive `bogusplugin`), `coredns_reload_failed_total` increments to `1`, and `/metrics` comes back via `OnRestartFailed`, **but `coredns_reload_version_info` switches to the rejected Corefile's SHA512** until the next reload succeeds:

```text
coredns_reload_failed_total 1
coredns_reload_version_info{hash="sha512",value="368cacdb8e86dcb8488328b65e2c6cbf9b4e65f198457188f6280bb59b6f3ff1169583e86b2f489c7752ab8581972265b66fb911b205a5dbf9ff99fa8ed17515"} 1
```

Do not assume a matching `coredns_reload_version_info` hash means the new config is active without also checking `coredns_reload_failed_total` and pod logs.

## Fast Triage: Separate a Stuck Metrics Listener from a DNS Outage

Before touching the `coredns` Deployment, confirm whether DNS is actually healthy and identify which failure mode broke `:9153/metrics`.

```mermaid
flowchart TD
    S["Alert: Prometheus cannot scrape CoreDNS :9153"] --> Q1{"Can a cluster Pod resolve DNS directly against each CoreDNS Pod IP?"}
    Q1 -- "No" --> D1["Active DNS outage: isolate failing replica or upstream first"]
    Q1 -- "Yes" --> Q2{"Does curl to PodIP:9153/metrics succeed from a debug Pod?"}
    Q2 -- "Yes (HTTP 200)" --> N1["CoreDNS metrics listener is healthy; check ServiceMonitor, scrape config, or NetworkPolicy"]
    Q2 -- "No (connection timeout)" --> N2["Check Pod IP routing, kube-proxy, or NetworkPolicy blocking TCP 9153"]
    Q2 -- "No (connection refused)" --> Q3{"Does Corefile have prometheus :9153 (not bare prometheus)?"}
    Q3 -- "No (missing or bare prometheus)" --> F1["Fix ConfigMap to prometheus :9153 and wait for reload"]
    Q3 -- "Yes" --> Q4{"Do CoreDNS logs show Failed to start metrics handler or Invalid TLS config?"}
    Q4 -- "Yes" --> F2["Listener is latched dead in uniq map; fix ConfigMap if needed, then run kubectl rollout restart"]
    Q4 -- "No" --> F3["Check older rotated logs or bind conflicts; run controlled kubectl rollout restart to reset listener"]
```

### Step 1: Verify DNS, Health, Readiness, and Metrics Per CoreDNS Replica

Do not test only the `kube-dns` ClusterIP Service - probe each CoreDNS Pod IP directly so you know whether one replica or every replica lost metrics. (For deeper per-replica DNS isolation, see [How to Compare CoreDNS Replicas to Isolate DNS Failures to One Kubernetes Node](https://oneuptime.com/blog/post/2026-11-24-how-to-compare-coredns-replicas-to-isolate-dns-failures-to-one-kubernetes-node/view).)

```bash
# List every CoreDNS pod, its IP, node, and restart count
kubectl get pods -n kube-system -l k8s-app=kube-dns -o wide

# Inspect recent reload and metrics errors across all CoreDNS pods
kubectl logs -n kube-system -l k8s-app=kube-dns --prefix=true --tail=100 \
  | grep -E "Reloading|Restart failed|Corefile parse failed|metrics handler|Invalid TLS config|SHA512"
```

Next, run an ephemeral debug pod in the cluster to check DNS `:53`, `/health` `:8080`, `/ready` `:8181`, and `/metrics` `:9153` against each CoreDNS Pod IP:

```bash
kubectl run dns-metrics-check --rm -it --restart=Never \
  --image=nicolaka/netshoot:latest -- sh -c '
for ip in 10.244.0.12 10.244.1.18; do
  echo "=== CoreDNS Pod $ip ==="
  dig +short +time=2 +tries=1 @${ip} kubernetes.default.svc.cluster.local A
  printf "health : "; curl -sS --max-time 2 "http://${ip}:8080/health"; echo
  printf "ready  : "; curl -sS --max-time 2 "http://${ip}:8181/ready"; echo
  printf "metrics: "; curl -sS --max-time 2 -o /dev/null -w "HTTP %{http_code}\n" "http://${ip}:9153/metrics" || true
done
'
```

Typical output when `:9153` is latched dead while DNS still works:

```text
=== CoreDNS Pod 10.244.0.12 ===
10.96.0.1
health : OK
ready  : OK
metrics: curl: (7) Failed to connect to 10.244.0.12 port 9153 after 1 ms: Connection refused
```

Notice that `health` and `ready` are both `OK` even though metrics are completely down - neither probe checks `:9153`. (Similarly, green `/health` and `/ready` probes do not guarantee upstream forwarding works; see [Check Upstream DNS When CoreDNS Health and Readiness Are Green](https://oneuptime.com/blog/post/2026-11-24-how-to-check-upstream-dns-resolution-when-coredns-health-and-readiness-endpoints-are-green/view).)

### Step 2: Inspect the Live `coredns` ConfigMap

Confirm that the `Corefile` itself is clean before attempting recovery:

```bash
kubectl get configmap coredns -n kube-system -o jsonpath='{.data.Corefile}'
```

Check specifically for four common `Corefile` mistakes:

1. **Bare `prometheus` without `:9153`**: defaults to `localhost:9153`, blocking Prometheus scrapes from outside the pod. Always specify `prometheus :9153`.
2. **Broken `tls` sub-block inside `prometheus :9153 { tls ... }`**: missing mounted file, wrong path, or invalid YAML causes `web.Validate()` to fail in `OnStartup()` and latches `:9153` closed.
3. **Conflicting `prometheus` bind address or port**: binding an IP not present on the pod interface or a port held by a sidecar/host process.
4. **Missing `prometheus :9153` in newly added custom server blocks**: every server block (`corp.internal:53 { ... }`) needs its own `prometheus :9153` directive so queries hitting that block are recorded in `coredns_dns_requests_total`. Multiple server blocks sharing `:9153` safely reuse one listener and registry via `registry.getOrSet()` and `uniq`.

## Safe Recovery Without Dropping Cluster DNS

Once the `Corefile` ConfigMap is verified and corrected, pick the recovery action that actually resets the broken state.

### Recovery Paths Compared

| Recovery Action | Restores Metrics After Syntax/Setup Failure? | Restores Metrics After Bare `prometheus` Fix? | Restores Metrics After Same-Port `:9153` Latch? | DNS Disruption Risk |
| :--- | :--- | :--- | :--- | :--- |
| Edit `ConfigMap/coredns` and wait for `reload` | Yes (after kubelet sync + reload interval, up to ~90s) | Yes | **No** (`m.lnSetup == false` skips `u.Unset(":9153")`) | Zero |
| Send `SIGUSR1` to CoreDNS process | Yes (re-runs `Instance.Restart`) | Yes | **No** (same process, same latched `uniq` map) | Zero |
| `kubectl rollout restart deployment/coredns` | Yes | Yes | **Yes** (fresh process, empty `uniq` map) | Zero when `replicas >= 2`, `lameduck` enabled, and PDB configured |
| Delete all CoreDNS Pods at once | Yes | Yes | Yes | **High** (causes cluster-wide DNS outage!) |

### Step 1: Verify Deployment Strategy, `lameduck`, and PodDisruptionBudget First

Never restart CoreDNS blindly on a cluster with a single replica or aggressive `maxUnavailable`. Check your Deployment rollout strategy, `lameduck` setting, and any PodDisruptionBudget first (if you run EKS with managed add-ons and a PDB, also check [Resolve CoreDNS Add-on Upgrades That Conflict with a PDB](https://oneuptime.com/blog/post/2026-11-24-eks-coredns-addon-pdb-upgrade-conflict/view)):

```bash
kubectl get deploy coredns -n kube-system \
  -o jsonpath='replicas={.spec.replicas} strategy={.spec.strategy}' && echo

kubectl get pdb -n kube-system
```

Make sure:
- `.spec.replicas` is at least `2` (spread across nodes with topology spread or pod anti-affinity).
- `.spec.strategy.rollingUpdate.maxUnavailable` is `1` (or `25%`) and `maxSurge` is at least `1`, so Kubernetes brings a new CoreDNS pod `Ready` before terminating an existing pod.
- Your `Corefile` includes `health { lameduck 5s }` so terminating CoreDNS pods continue answering in-flight DNS queries while kube-proxy removes their endpoint from iptables/IPVS/eBPF maps.

### Step 2: Roll Out Fresh CoreDNS Pods Safely

If `:9153/metrics` did not come back after fixing the `Corefile` ConfigMap and waiting for kubelet's ConfigMap sync plus the `reload` interval (remember Kubernetes ConfigMap volume updates propagate asynchronously per [Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)), perform a controlled rolling restart:

```bash
# Trigger a rolling restart one pod at a time
kubectl rollout restart deployment/coredns -n kube-system

# Watch pods replace sequentially and wait for Ready
kubectl rollout status deployment/coredns -n kube-system --timeout=180s
```

### Step 3: Verify Metrics and Active Corefile Hash on Every New Replica

Confirm every newly scheduled pod exposes `:9153/metrics`, reports `coredns_reload_failed_total 0`, and has `coredns_plugin_enabled{name="prometheus"} 1`:

```bash
POD_IPS=$(kubectl get pods -n kube-system -l k8s-app=kube-dns \
  -o jsonpath='{range .items[*]}{.metadata.name}={.status.podIP}{"\n"}{end}')

kubectl run verify-metrics --rm -i --restart=Never --image=curlimages/curl:8.11.1 -- \
  sh -c '
for entry in "$@"; do
  pod="${entry%%=*}"
  ip="${entry#*=}"
  echo "=== $pod ($ip) ==="
  curl -sS --max-time 3 "http://${ip}:9153/metrics" \
    | grep -E "^coredns_(build_info|reload_failed_total|reload_version_info|plugin_enabled)"
done
' _ $POD_IPS
```

Expected healthy output per replica:

```text
coredns_build_info{goversion="go1.27.3",revision="a6fde3f",version="1.15.0"} 1
coredns_plugin_enabled{name="cache",server="dns://:53",view="",zone="."} 1
coredns_plugin_enabled{name="forward",server="dns://:53",view="",zone="."} 1
coredns_plugin_enabled{name="kubernetes",server="dns://:53",view="",zone="."} 1
coredns_plugin_enabled{name="prometheus",server="dns://:53",view="",zone="."} 1
coredns_reload_failed_total 0
```

Note that `coredns_reload_version_info` only appears after at least one `reload` event occurs during a pod's lifetime; on a freshly booted pod, check the startup log line `[INFO] plugin/reload: Running configuration SHA512 = ...` to verify every replica loaded the identical Corefile hash.

## Pre-Flight Corefile Validation (Since CoreDNS Has No `-validate` Flag)

A major reason broken Corefiles reach production clusters is that operators expect a built-in lint flag like `nginx -t` or `named-checkconf`. Inspecting `coredns -h` (and [`coremain/run.go`](https://github.com/coredns/coredns/blob/v1.15.0/coremain/run.go)) confirms **CoreDNS `v1.15.0` has no `-validate` or `--dry-run` flag**:

```text
Usage of /coredns:
  -conf string
    	Corefile to load (default "Corefile")
  -dns.port string
    	Default port (default "53")
  -log-format string
    	Log format (text or json) (default "text")
  -p string
    	Default port (default "53")
  -pidfile string
    	Path to write pid file
  -plugins
    	List installed plugins
  -quiet
    	Quiet mode (no initialization output)
  -version
    	Show version
```

There are two additional traps when validating a Kubernetes `Corefile` in CI:

1. **Running a Kubernetes `Corefile` outside a cluster fails immediately** on the `kubernetes` plugin (`plugin/kubernetes: unable to load in-cluster configuration, KUBERNETES_SERVICE_HOST and KUBERNETES_SERVICE_PORT must be defined`).
2. **Even on a cold boot, `uniq.ForEach()` swallows `prometheus` startup errors**, so a CoreDNS container with a broken `prometheus` TLS or bind config stays `running` with `/health` and `/ready` returning `200 OK` while `:9153/metrics` refuses connections.

Because of both facts, a reliable pre-flight check must boot the exact cluster CoreDNS image inside the target cluster (in an isolated validation Pod using the `coredns` ServiceAccount), wait for startup, and verify **four** conditions: `/health` is `200`, `/ready` is `200`, **`/metrics` is `200`**, and the container logs contain **zero `[ERROR]` lines**.

```mermaid
flowchart LR
    A["Candidate Corefile PR"] --> B["Create temporary ConfigMap coredns-candidate"]
    B --> C["Run ephemeral validation Pod with cluster CoreDNS image and ServiceAccount"]
    C --> D["Probe :8080/health, :8181/ready, :9153/metrics, and DNS :53 inside Pod"]
    D --> E{"All HTTP 200 and zero ERROR logs?"}
    E -- "No" --> F["Abort rollout and report exact CoreDNS log error"]
    E -- "Yes" --> G["Apply ConfigMap coredns"]
    G --> H["Verify coredns_reload_failed_total == 0 and matching SHA512 on all pods"]
```

### In-Cluster Pre-Flight Validation Job

Put your candidate `Corefile` into a temporary ConfigMap (`coredns-candidate`) in `kube-system` and run a validation Job using a Kubernetes native sidecar (`initContainers` with `restartPolicy: Always`, GA in Kubernetes `1.29+`). Running `coredns-test` as a native sidecar avoids PID-sharing UID mismatches (`coredns/coredns:1.15.0` runs as UID `65532` while `curlimages/curl:8.11.1` runs as UID `100`), waits for `startupProbe` before running checks, and lets kubelet cleanly terminate `coredns-test` as soon as `validator` finishes. Probing `${POD_IP}` instead of `127.0.0.1` also catches a bare `prometheus` directive that accidentally bound `localhost:9153`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: coredns-corefile-preflight
  namespace: kube-system
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 60
  ttlSecondsAfterFinished: 300
  template:
    spec:
      serviceAccountName: coredns
      restartPolicy: Never
      initContainers:
        - name: coredns-test
          image: coredns/coredns:1.15.0
          restartPolicy: Always
          args: ["-conf", "/etc/coredns/Corefile"]
          startupProbe:
            httpGet:
              path: /health
              port: 8080
            periodSeconds: 1
            failureThreshold: 20
          volumeMounts:
            - name: candidate-config
              mountPath: /etc/coredns
              readOnly: true
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              add: ["NET_BIND_SERVICE"]
              drop: ["ALL"]
            readOnlyRootFilesystem: true
      containers:
        - name: validator
          image: curlimages/curl:8.11.1
          env:
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
          command:
            - /bin/sh
            - -ec
            - |
              echo "Checking /health..."
              curl -fsS --max-time 3 "http://${POD_IP}:8080/health"
              echo ""
              echo "Checking /ready (waiting up to 20s for plugin sync)..."
              i=0
              until curl -fsS --max-time 3 "http://${POD_IP}:8181/ready"; do
                i=$((i + 1))
                [ "$i" -lt 20 ] || exit 1
                sleep 1
              done
              echo ""
              echo "Checking /metrics on Pod IP (${POD_IP}:9153)..."
              METRICS=$(curl -fsS --max-time 3 "http://${POD_IP}:9153/metrics")
              echo "$METRICS" | grep -q '^coredns_plugin_enabled{.*name="prometheus".*} 1'
              echo "$METRICS" | grep -q '^coredns_reload_failed_total 0'
              echo "Checking DNS :53..."
              nslookup -type=A kubernetes.default.svc.cluster.local "${POD_IP}" >/dev/null
              echo "Pre-flight passed: health, ready, Pod-IP metrics, and DNS :53 are all active."
      volumes:
        - name: candidate-config
          configMap:
            name: coredns-candidate
```

Run it before updating the live `coredns` ConfigMap (delete any previous run first because Kubernetes Job templates are immutable):

```bash
kubectl create configmap coredns-candidate -n kube-system \
  --from-file=Corefile=./Corefile.candidate --dry-run=client -o yaml | kubectl apply -f -

kubectl delete job coredns-corefile-preflight -n kube-system --ignore-not-found
kubectl apply -f coredns-corefile-preflight.yaml
kubectl wait --for=condition=complete job/coredns-corefile-preflight -n kube-system --timeout=75s

# Also verify zero [ERROR] lines in the coredns-test container logs
kubectl logs -n kube-system job/coredns-corefile-preflight -c coredns-test | tee /tmp/preflight.log
! grep -q '\[ERROR\]' /tmp/preflight.log
```

If you run a cluster older than Kubernetes `1.29` (without native sidecars), run `coredns-test` in a temporary standalone Pod, execute the same `POD_IP` probes from a debug Pod, check its logs for `[ERROR]`, and delete the Pod when done. If you use a `tls` block inside `prometheus :9153`, mount the same TLS Secret into `coredns-test` and probe `https://${POD_IP}:9153/metrics` with `--cacert` so `web.Validate()` and TLS handshake errors are caught before touching production CoreDNS.

## Prometheus Alerting Rules That Catch Silent Metrics Loss

Relying solely on `coredns_reload_failed_total` creates a blind spot:

- On a **Corefile syntax error**, `coredns_reload_failed_total` stays `0`.
- On a **`prometheus` `OnStartup()` failure**, `:9153/metrics` stops responding entirely so `coredns_reload_failed_total` cannot even be scraped (and remains `0` anyway).
- On a **dropped `prometheus` directive** or **bare `prometheus` loopback bind**, scrapes either fail (`up == 0`) or lose zone metrics with `coredns_reload_failed_total == 0`.

Pair four complementary Prometheus rules so every failure path fires cleanly (for broader CoreDNS latency and cache dashboards, see [How to Implement CoreDNS Prometheus Metrics and Monitoring for DNS Performance](https://oneuptime.com/blog/post/2026-02-09-coredns-prometheus-dns-performance/view)).

The alerting rules below were validated with `promtool check rules` and `promtool test rules` using `quay.io/prometheus/prometheus:v3.16.0` (adjust `job="coredns"` if your Prometheus scrape job uses another name such as `kube-dns` in `kube-prometheus-stack`; the `by (cluster)` clauses work identically in single-cluster Prometheus without a `cluster` label and in multi-cluster Thanos/Mimir deployments):

```yaml
groups:
  - name: coredns.reload.and.metrics
    interval: 30s
    rules:
      - alert: CoreDNSMetricsEndpointDown
        expr: up{job="coredns"} == 0
        for: 2m
        labels:
          severity: critical
          component: coredns
        annotations:
          summary: "CoreDNS metrics endpoint unreachable on {{ $labels.instance }}"
          description: "Prometheus cannot scrape {{ $labels.instance }} (:9153/metrics) for over 2 minutes. DNS may still be serving traffic if the prometheus plugin failed to rebind during a Corefile reload."

      - alert: CoreDNSReloadFailed
        expr: increase(coredns_reload_failed_total{job="coredns"}[15m]) > 0
        for: 1m
        labels:
          severity: warning
          component: coredns
        annotations:
          summary: "CoreDNS Corefile reload failed on {{ $labels.instance }}"
          description: "CoreDNS rejected a Corefile reload on {{ $labels.instance }} and rolled back to the previous DNS configuration. Inspect pod logs and ConfigMap coredns before the next rollout."

      - alert: CoreDNSConfigVersionMismatch
        expr: count by (cluster) (count by (cluster, value) (coredns_reload_version_info{job="coredns"} == 1)) > 1
        for: 5m
        labels:
          severity: warning
          component: coredns
        annotations:
          summary: "CoreDNS replicas report mismatched Corefile SHA512 hashes"
          description: "More than one distinct SHA512 hash is reported by coredns_reload_version_info across CoreDNS pods for over 5 minutes. Check for partial ConfigMap propagation or failed reloads."

      - alert: CoreDNSPrometheusPluginMissing
        expr: up{job="coredns"} == 1 unless on(cluster, instance) (count by (cluster, instance) (coredns_plugin_enabled{job="coredns",name="prometheus"} == 1) > 0)
        for: 3m
        labels:
          severity: warning
          component: coredns
        annotations:
          summary: "CoreDNS prometheus plugin not active in any server block on {{ $labels.instance }}"
          description: "Metrics scraping succeeded on {{ $labels.instance }}, but coredns_plugin_enabled reports no active prometheus plugin handler."
```

Note that `CoreDNSPrometheusPluginMissing` catches a scraped endpoint that returns HTTP `200` without any active `prometheus` plugin handler; if you maintain additional custom zone server blocks, verify per-zone coverage explicitly with `coredns_plugin_enabled{job="coredns",name="prometheus",zone="<custom-zone>"} == 1`.

### Unit-Test Your Rules with `promtool`

Keep a `promtool` test file alongside your `PrometheusRule` manifest in Git so PromQL edits never silently break CoreDNS alerting:

```yaml
rule_files:
  - coredns-reload-rules.yml

evaluation_interval: 30s

tests:
  - interval: 30s
    input_series:
      - series: 'up{job="coredns",instance="10.244.0.5:9153"}'
        values: '1 1 0 0 0 0 0 0 0 0 0 0 0 0 0'
      - series: 'up{job="coredns",instance="10.244.1.6:9153"}'
        values: '1x15'
      - series: 'up{job="coredns",instance="10.244.2.7:9153"}'
        values: '1x15'
      - series: 'coredns_reload_failed_total{job="coredns",instance="10.244.1.6:9153"}'
        values: '0 0 1 1 1 1 1 1 1 1 1 1 1 1 1'
      - series: 'coredns_reload_version_info{job="coredns",instance="10.244.0.5:9153",hash="sha512",value="aaa111"}'
        values: '1x15'
      - series: 'coredns_reload_version_info{job="coredns",instance="10.244.1.6:9153",hash="sha512",value="bbb222"}'
        values: '1x15'
      - series: 'coredns_plugin_enabled{job="coredns",instance="10.244.1.6:9153",name="prometheus",server="dns://:53",zone="."}'
        values: '1x15'
    alert_rule_test:
      - eval_time: 3m30s
        alertname: CoreDNSMetricsEndpointDown
        exp_alerts:
          - exp_labels:
              severity: critical
              component: coredns
              job: coredns
              instance: "10.244.0.5:9153"
            exp_annotations:
              summary: "CoreDNS metrics endpoint unreachable on 10.244.0.5:9153"
              description: "Prometheus cannot scrape 10.244.0.5:9153 (:9153/metrics) for over 2 minutes. DNS may still be serving traffic if the prometheus plugin failed to rebind during a Corefile reload."
      - eval_time: 2m30s
        alertname: CoreDNSReloadFailed
        exp_alerts:
          - exp_labels:
              severity: warning
              component: coredns
              job: coredns
              instance: "10.244.1.6:9153"
            exp_annotations:
              summary: "CoreDNS Corefile reload failed on 10.244.1.6:9153"
              description: "CoreDNS rejected a Corefile reload on 10.244.1.6:9153 and rolled back to the previous DNS configuration. Inspect pod logs and ConfigMap coredns before the next rollout."
      - eval_time: 5m30s
        alertname: CoreDNSConfigVersionMismatch
        exp_alerts:
          - exp_labels:
              severity: warning
              component: coredns
            exp_annotations:
              summary: "CoreDNS replicas report mismatched Corefile SHA512 hashes"
              description: "More than one distinct SHA512 hash is reported by coredns_reload_version_info across CoreDNS pods for over 5 minutes. Check for partial ConfigMap propagation or failed reloads."
      - eval_time: 3m30s
        alertname: CoreDNSPrometheusPluginMissing
        exp_alerts:
          - exp_labels:
              severity: warning
              component: coredns
              job: coredns
              instance: "10.244.2.7:9153"
            exp_annotations:
              summary: "CoreDNS prometheus plugin not active in any server block on 10.244.2.7:9153"
              description: "Metrics scraping succeeded on 10.244.2.7:9153, but coredns_plugin_enabled reports no active prometheus plugin handler."

  - interval: 30s
    input_series:
      - series: 'coredns_reload_version_info{cluster="prod-us",job="coredns",instance="10.244.0.5:9153",hash="sha512",value="aaa111"}'
        values: '1x15'
      - series: 'coredns_reload_version_info{cluster="prod-eu",job="coredns",instance="10.244.0.5:9153",hash="sha512",value="bbb222"}'
        values: '1x15'
    alert_rule_test:
      - eval_time: 6m
        alertname: CoreDNSConfigVersionMismatch
        exp_alerts: []
```

Run both checks in CI:

```bash
promtool check rules coredns-reload-rules.yml
promtool test rules coredns-reload-rules-test.yml
```

### Alerting Coverage Matrix: Separating Telemetry Loss from DNS Outages

When `CoreDNSMetricsEndpointDown` pages an on-call engineer at 3 AM, the single most important question is: **are cluster workloads failing DNS lookups right now, or did only `:9153` stop answering?**

| Signal / Monitor | Catches Latched `:9153`? | Catches Rejected Corefile Reload? | Catches Syntax Error (Parse Warning)? | Confirms Live DNS Resolution? |
| :--- | :--- | :--- | :--- | :--- |
| `CoreDNSMetricsEndpointDown` (`up == 0`) | Yes | No | No | No |
| `CoreDNSReloadFailed` (`coredns_reload_failed_total`) | No | Yes | No | No |
| `CoreDNSConfigVersionMismatch` (`coredns_reload_version_info`) | No | Partial (split replicas) | Partial (if some pods reloaded) | No |
| Log alert on `Corefile parse failed` or `Failed to start metrics handler` | Yes | Yes | Yes | No |
| Synthetic [OneUptime DNS Monitor](https://oneuptime.com/docs/en/monitor/dns-monitor) | No (stays green) | No (stays green) | No (stays green) | **Yes** |

That separation is where pairing Prometheus alerting with [OneUptime](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) removes guesswork during an incident:

- Route `CoreDNSMetricsEndpointDown`, `CoreDNSReloadFailed`, and `CoreDNSConfigVersionMismatch` from Alertmanager into OneUptime using the [Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager), alongside cluster pod and deployment visibility via [OneUptime Kubernetes Monitoring](https://oneuptime.com/docs/en/monitor/kubernetes-monitor).
- Run a [OneUptime DNS Monitor](https://oneuptime.com/docs/en/monitor/dns-monitor) against your cluster or internal resolver records. If `CoreDNSMetricsEndpointDown` fires while the DNS Monitor remains green and Kubernetes pods remain `Ready`, the on-call engineer immediately knows DNS data-plane resolution is intact and can inspect `ConfigMap/coredns`, run the pre-flight check, and schedule a controlled `kubectl rollout restart deployment/coredns -n kube-system` instead of declaring a P1 DNS outage.

## Summary Checklist

1. **Expect DNS `:53`, `/health`, and `/ready` to stay green** even when `:9153/metrics` dies during a `Corefile` reload - Caddy protects DNS file descriptors, while `plugin/pkg/uniq.ForEach()` discards `metrics.OnStartup()` errors.
2. **Do not keep editing the ConfigMap or sending `SIGUSR1`** if `:9153` failed to start on the same bind address. Because `Metrics.OnRestart()` skips `u.Unset(m.Addr)` whenever `m.lnSetup` is `false`, the `:9153` key stays latched as `done` until process restart.
3. **Fix the `Corefile` first, then run a controlled `kubectl rollout restart deployment/coredns -n kube-system`** after verifying `replicas >= 2`, `lameduck`, and your PodDisruptionBudget.
4. **Validate every `Corefile` change in an ephemeral in-cluster Pod** that checks `/health`, `/ready`, `/metrics`, and zero `[ERROR]` logs - CoreDNS has no `-validate` CLI flag and does not exit non-zero when `prometheus` fails to bind.
5. **Alert on `up{job="coredns"} == 0` alongside `coredns_reload_failed_total`**, and pair those alerts with synthetic DNS monitoring so you always know whether DNS resolution or only CoreDNS telemetry is degraded.

## References

- [CoreDNS `prometheus` (metrics) Plugin Documentation](https://coredns.io/plugins/metrics/)
- [CoreDNS `reload` Plugin Documentation](https://coredns.io/plugins/reload/)
- [CoreDNS `health` Plugin Documentation](https://coredns.io/plugins/health/)
- [CoreDNS `ready` Plugin Documentation](https://coredns.io/plugins/ready/)
- [CoreDNS `v1.15.0` Release Notes & Source](https://github.com/coredns/coredns/releases/tag/v1.15.0)
- [CoreDNS `v1.15.0` `coremain/run.go`](https://github.com/coredns/coredns/blob/v1.15.0/coremain/run.go)
- [CoreDNS `v1.15.0` `plugin/metrics/setup.go`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/metrics/setup.go)
- [CoreDNS `v1.15.0` `plugin/metrics/metrics.go`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/metrics/metrics.go)
- [CoreDNS `v1.15.0` `plugin/pkg/uniq/uniq.go`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/pkg/uniq/uniq.go)
- [CoreDNS `v1.15.0` `plugin/reload/reload.go`](https://github.com/coredns/coredns/blob/v1.15.0/plugin/reload/reload.go)
- [`coredns/caddy` `v1.1.4` `caddy.go` (`Instance.Restart`)](https://github.com/coredns/caddy/blob/v1.1.4/caddy.go)
- [Kubernetes Documentation: Customizing DNS Service](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/)
- [Kubernetes Documentation: Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
