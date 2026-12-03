# How to Preserve OpAMP Collector Identity and Cached Config Across Pod Restarts

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Kubernetes, Persistence

Description: Persist the OpAMP Supervisor storage directory across Kubernetes pod restarts to keep collector identity, avoid ghost agents, and boot from cached remote config.

You run the OpenTelemetry Collector under the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor) in Kubernetes with `storage::directory` on the container filesystem or an `emptyDir` volume. Everything looks fine until pods restart during a rollout, node drain, or OOM kill.

Two problems show up immediately. First, your OpAMP fleet view fills with disconnected ghost agents because every restart generates a new `instance_uid` (and changes `service.instance.id` in Collector self-telemetry):

```json
{
    "01a23bb2-9691-764d-b8cd-aa174d21940e": {
        "instance_id": "01a23bb2-9691-764d-b8cd-aa174d21940e",
        "service_instance_id": "01a23bb2-9691-764d-b8cd-aa174d21940e",
        "connected": false,
        "healthy": false
    },
    "01a23bb2-ab83-7849-9c84-9d861e890174": {
        "instance_id": "01a23bb2-ab83-7849-9c84-9d861e890174",
        "service_instance_id": "01a23bb2-ab83-7849-9c84-9d861e890174",
        "connected": true,
        "healthy": true
    }
}
```

Second, if a pod restarts while your OpAMP control plane is unreachable, the Collector loses its cached remote configuration. Without a startup fallback, it starts with no receivers or pipelines and OTLP clients get connection refused (`000` from `curl`):

```text
2026-12-03T11:38:21.875Z	info	supervisor	supervisor/supervisor.go:419	Supervisor starting	{"id": "01a23bb2-c4f4-71dc-90da-754832d586f8"}
2026-12-03T11:38:21.875Z	error	supervisor	supervisor/supervisor.go:731	Failed to connect to the OpAMP server	{"error": "dial tcp 127.0.0.1:4325: connect: connection refused"}
```

This post covers what the Supervisor writes to `storage::directory`, how Collector identity and `agent::instance_id` behave, how to choose and secure Kubernetes storage (`StatefulSet` PVC vs `DaemonSet` `hostPath` vs `Deployment` `emptyDir`), and what breaks when two pods share storage or an `instance_id`.

All Supervisor behaviors, file layouts, errors, and duplicate-identity scenarios below were reproduced locally using the official **v0.166.0** release binaries of `opampsupervisor` and `otelcol-contrib` with a test server built on [opamp-go](https://github.com/open-telemetry/opamp-go) v0.25.0. The Kubernetes manifests are derived from the v0.166.0 release Dockerfiles and Kubernetes volume semantics rather than applied to a live cluster. The OpAMP Supervisor is **alpha**, so re-verify defaults and file layouts when upgrading.

## What Lives Inside `storage::directory`

The Supervisor writes all runtime state to `storage::directory` (default `/var/lib/otelcol/supervisor` on Linux/macOS, `%ProgramData%\Otelcol\Supervisor` on Windows), creating it with mode `0700` in [`NewSupervisor`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L276).

After a v0.166.0 Supervisor connects, applies a remote config with `agent::automatic_config_rollback: true`, and starts the Collector, the directory holds:

```text
drwx------  7 user  group   224 Dec  3 11:38 .
-rw-r--r--  1 user  group  2889 Dec  3 11:38 agent.log
-rw-------  1 user  group  1484 Dec  3 11:38 effective.yaml
-rw-------  1 user  group   311 Dec  3 11:38 last_recv_remote_config.dat
-rw-------  1 user  group   311 Dec  3 11:38 last_working_remote_config.dat
-rw-------  1 user  group   207 Dec  3 11:38 persistent_state.yaml
```

`persistent_state.yaml` stores the UUID and the last remote config status (with the config hash hex-encoded):

```yaml
instance_id: 01a23bb2-9691-764d-b8cd-aa174d21940e
last_remote_config_status:
    status: 1
    last_remote_config_hash: fc5a4337cb449c1632792cb67502b17997ecb6fab4579a8ec98c1cac5dd49641
    error_message: ""
```

Here is the full file inventory in v0.166.0, verified from [`supervisor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L75-L87), [`persistence.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go), and [`commander_others.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/commander/commander_others.go#L31-L33):

| File | Mode | Format | Purpose | Impact if lost |
|---|---|---|---|---|
| `persistent_state.yaml` | `0600` | YAML | `instance_id` (UUID) and `last_remote_config_status` | New UUIDv7 (ghost agent), status resets to `UNSET` |
| `last_recv_remote_config.dat` | `0600` | Protobuf (`AgentRemoteConfig`) | Latest remote config (`accepts_remote_config: true`) | Outage restart cannot resume previous remote config |
| `last_working_remote_config.dat` | `0600` | Protobuf (`AgentRemoteConfig`) | Last `APPLIED` config (`automatic_config_rollback: true`) | Restart after bad config cannot auto-rollback |
| `last_recv_own_telemetry_config.dat` | `0600` | Protobuf (`ConnectionSettingsOffers`) | Server-pushed own metrics, logs, and traces settings | Self-telemetry destinations wait for server reconnect |
| `effective.yaml` | `0600` | YAML | Merged config handed to Collector | Rewritten on start (bootstrap writes noop config first) |
| `agent.log` | `0644` | Text / JSON | Collector stdout/stderr when `passthrough_logs: false` | Truncated on start (`O_TRUNC`); skipped if passthrough enabled |
| `validate-config-*.yaml` | `0600` | YAML | Temp file used when `agent::validate_config: true` | Transient; directory must stay writable at runtime |

Two runtime details are easy to miss:

- **Interrupted applies recover cleanly.** In [`Start()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L394-L401), if `persistent_state.yaml` has `status: 2` (`APPLYING`) on startup, the Supervisor flips it to `FAILED` (`3`) with `"Remote configuration application was interrupted by a Supervisor restart"`. With `automatic_config_rollback: true`, it then boots from `last_working_remote_config.dat`.
- **Server-pushed `OpAMPConnectionSettings` are NOT persisted in v0.166.0.** [`onOpampConnectionSettings`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1111-L1192) keeps redirected server endpoints, offered client certificates, and heartbeat overrides in memory only; after a restart, the Supervisor reconnects using `supervisor.yaml`.

```mermaid
flowchart TD
    A["Supervisor starts"] --> B{"persistent_state.yaml has valid UUID?"}
    B -->|Yes| C["Reuse stored instance_id and status"]
    B -->|No| D["Seed from agent::instance_id or generate UUIDv7"]
    C --> E{"last_recv_remote_config.dat exists?"}
    D --> E
    E -->|Yes| F{"Rollback enabled and last status FAILED?"}
    F -->|"Yes, last_working exists"| G["Boot with last_working_remote_config.dat"]
    F -->|"No, or no last_working"| H["Boot with last_recv_remote_config.dat"]
    E -->|No| I{"startup_fallback_configs set?"}
    I -->|"Yes, server unreachable"| J["Boot with startup_fallback_configs"]
    I -->|"No, or already connected"| K["Boot with local config_files or no pipelines"]
```

Persistent storage covers restarts after the first remote config arrives; `startup_fallback_configs` covers brand-new nodes booting during an outage. For the first-boot outage path, see [How to Start an OpAMP-Managed Collector When the Server Is Down on First Boot](https://oneuptime.com/blog/post/2026-12-03-opamp-collector-first-boot-outage-fallback/view).

### Enable `agent::passthrough_logs: true` in Kubernetes

When `agent::passthrough_logs` is `false` (default), `agent.log` grows without built-in rotation while the Collector stays up and hides logs from `kubectl logs`. Turning `agent::passthrough_logs: true` on forwards Collector stdout and stderr through the Supervisor logger (`stdout` by default) and avoids creating `agent.log` at all. In my local v0.166.0 run (with rollback disabled), that left only three small files (~2 KB total; four files with `automatic_config_rollback: true`):

```text
-rw-------  1 user  group  1484 Dec  3 11:38 effective.yaml
-rw-------  1 user  group   311 Dec  3 11:38 last_recv_remote_config.dat
-rw-------  1 user  group   207 Dec  3 11:38 persistent_state.yaml
```

## Collector Identity: UUIDv7, `agent::instance_id`, and `service.instance.id`

Following [opamp-spec PR #186](https://github.com/open-telemetry/opamp-spec/pull/186) (referenced in [issue #32034](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32034)), OpAMP standardized on 16-byte **UUIDv7** identifiers rather than 26-character ULIDs.

In v0.166.0, the standalone `opamp` Collector extension still parses both UUID and ULID strings ([`parseInstanceIDString`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go#L388-L400)), but the **OpAMP Supervisor** strictly validates `agent::instance_id` with `uuid.Parse` ([`Agent.Validate()`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go#L258-L262)) and generates UUIDv7 via `uuid.NewV7()`. Passing a ULID fails immediately:

```text
2026/12/03 11:39:08 failed to create supervisor: error validating config: agent: agent::instance_id must be a valid UUID string when set: invalid UUID length: 26
```

### Keeping `instance_uid` and `service.instance.id` aligned

Issue [#32034](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32034) noted that querying self-monitoring metrics by OpAMP `instance_uid` breaks when `service.instance.id` differs. Under the Supervisor, they match automatically because [`templates/opampextension.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml) injects `persistentState.InstanceID` into both fields of `effective.yaml`:

```yaml
extensions:
    opamp:
        instance_uid: 01a23bb2-9691-764d-b8cd-aa174d21940e
service:
    telemetry:
        resource:
            attributes:
                - name: service.instance.id
                  value: 01a23bb2-9691-764d-b8cd-aa174d21940e
```

If you also want to link Collector telemetry to the Supervisor process itself, set `agent::description::include_supervisor_instance_id: true` to add a separate `supervisor.service.instance.id` attribute.

### Precedence: `persistent_state.yaml` overrides `agent::instance_id`

In [`loadOrCreatePersistentState`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/persistence.go#L82-L94), `agent::instance_id` is **only a first-boot seed**:

```mermaid
flowchart TD
    A["loadOrCreatePersistentState"] --> B{"persistent_state.yaml has non-nil UUID?"}
    B -->|Yes| C["Keep ID from disk (ignores agent::instance_id)"]
    B -->|No| D{"agent::instance_id set?"}
    D -->|Yes| E["Seed persistent_state.yaml from agent::instance_id"]
    D -->|No| F["Generate UUIDv7 and save to persistent_state.yaml"]
    C --> G{"Server sends AgentIdentification?"}
    E --> G
    F --> G
    G -->|Yes| H["Persist new_instance_uid and restart Collector"]
    G -->|No| I["Keep current instance_id"]
```

Local v0.166.0 runs confirmed three implications:

1. Supervisor config supports `${env:...}` via Collector `confmap`, so `agent::instance_id: ${env:COLLECTOR_INSTANCE_ID}` seeds a fresh `persistent_state.yaml`.
2. Changing `COLLECTOR_INSTANCE_ID` later while keeping `persistent_state.yaml` does nothing: the Supervisor still logs the ID already on disk.
3. When the server sends `AgentIdentification.new_instance_uid`, the Supervisor updates `persistent_state.yaml`, restarts the Collector with the new `service.instance.id`, and keeps the server-assigned UUID across restarts.

Pinning `agent::instance_id` on an `emptyDir` only solves half the problem: you preserve the UUID, but you still lose `last_recv_remote_config.dat`, rollback state, own-telemetry settings, and `last_remote_config_status`. Persist `storage::directory` to keep both identity and cached configuration.

## Kubernetes Storage Trade-Offs: StatefulSet vs DaemonSet vs Deployment

| Workload and Volume | Preserves `instance_id` | Preserves cached config | Survives node rescheduling | `fsGroup` applies | Best fit |
|---|---|---|---|---|---|
| `StatefulSet` + `volumeClaimTemplates` (RWO PVC) | Yes | Yes | Yes (with CSI network storage) | Yes | Gateway Collectors and fixed-size pools |
| `DaemonSet` + `hostPath` | Yes (per node) | Yes (per node) | N/A (new node gets new ID) | **No** | Per-node log/metric agents |
| `Deployment` + `emptyDir` | No | No | No | Yes | HPA-scaled stateless pools with server-side TTL cleanup |
| `Deployment` + shared RWX PVC | **Broken** | **Broken** | **Broken** | Varies | **Never use** - causes file races and duplicate IDs |

- **Gateway Collectors (`StatefulSet` + RWO PVC):** Each ordinal (`otel-gateway-0`, `otel-gateway-1`) owns a dedicated `ReadWriteOnce` PVC. Restarts and rescheduling to other nodes keep the same identity and cached config. With `passthrough_logs: true`, `100Mi` (or your StorageClass minimum) is plenty.
- **Node agents (`DaemonSet` + `hostPath`):** Each pod already represents one host, so a node-local `hostPath` (`/var/lib/otelcol/supervisor`) preserves identity and cached config across pod restarts and DaemonSet rollouts without creating one PVC per node. New autoscaled nodes legitimately start with a new UUIDv7; combine with `startup_fallback_configs` for first-boot outages.
- **Stateless autoscaling (`Deployment` + `emptyDir`):** Use this only when pods are intentionally ephemeral and your OpAMP server expires disconnected agents automatically.

## Permissions and `securityContext`

Both the published GHCR image ([`opentelemetry-collector-releases` v0.166.0 Dockerfile](https://github.com/open-telemetry/opentelemetry-collector-releases/blob/cmd/opampsupervisor/v0.166.0/cmd/opampsupervisor/Dockerfile), Alpine 3.24) and the contrib [`Dockerfile`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/Dockerfile) run as **UID `10001` / GID `10001`**. The GHCR image ships only `/usr/local/bin/opampsupervisor` and does not pre-create `/var/lib/otelcol/supervisor`, so production deployments typically build an image bundling both `opampsupervisor` and `otelcol-contrib` (or copy the Collector binary in an `initContainer`).

When `storage::directory` is not writable by UID `10001`, v0.166.0 exits immediately with one of two errors (reproduced locally):

```text
# Existing mount point owned by root:root (0755)
failed to start supervisor: open /var/lib/otelcol/supervisor/persistent_state.yaml: permission denied

# Default /var/lib/otelcol/supervisor missing under non-writable /var/lib
failed to create supervisor: error creating storage dir: mkdir /var/lib/otelcol: permission denied
```

### `StatefulSet` with per-pod PVC and `fsGroup: 10001`

For CSI-backed PVCs, Kubernetes honors [`securityContext.fsGroup`](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/). Setting `fsGroup: 10001` and `fsGroupChangePolicy: OnRootMismatch` makes the mounted volume writable by UID `10001`, and `readOnlyRootFilesystem: true` works cleanly because all runtime writes stay inside `storage::directory`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: otel-supervisor-config
  namespace: observability
data:
  supervisor.yaml: |
    server:
      endpoint: wss://opamp.internal.example.com/v1/opamp

    capabilities:
      accepts_remote_config: true
      reports_effective_config: true
      reports_health: true
      reports_own_metrics: true

    storage:
      directory: /var/lib/otelcol/supervisor

    agent:
      executable: /usr/local/bin/otelcol-contrib
      passthrough_logs: true
      automatic_config_rollback: true

    healthcheck:
      endpoint: 0.0.0.0:13133
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: otel-gateway
  namespace: observability
spec:
  serviceName: otel-gateway
  replicas: 2
  selector:
    matchLabels:
      app: otel-gateway
  template:
    metadata:
      labels:
        app: otel-gateway
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        fsGroupChangePolicy: OnRootMismatch
      containers:
        - name: supervisor
          # Image combining opampsupervisor v0.166.0 and otelcol-contrib v0.166.0 (USER 10001:10001)
          image: registry.example.com/observability/otel-opamp-supervisor:0.166.0
          args: ["--config=/etc/otel/supervisor.yaml"]
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          ports:
            - name: otlp-grpc
              containerPort: 4317
            - name: otlp-http
              containerPort: 4318
            - name: health
              containerPort: 13133
          readinessProbe:
            httpGet:
              path: /health
              port: health
          volumeMounts:
            - name: config
              mountPath: /etc/otel
              readOnly: true
            - name: supervisor-state
              mountPath: /var/lib/otelcol/supervisor
      volumes:
        - name: config
          configMap:
            name: otel-supervisor-config
  volumeClaimTemplates:
    - metadata:
        name: supervisor-state
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Mi
```

The Supervisor `/health` endpoint verifies that both `persistentState` and the initial merged config state are loaded.

### `DaemonSet` with `hostPath` and an ownership `initContainer`

Kubernetes **does not apply `fsGroup` to [`hostPath` volumes](https://kubernetes.io/docs/reference/storage/volume-types/#hostpath)**. When kubelet creates a `hostPath` via `type: DirectoryOrCreate`, it is owned by `root:root` (`0755`), causing UID `10001` to fail with `permission denied`. Unless your node image pre-creates the directory for `10001:10001`, add a short `initContainer` while keeping the main container non-root:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: otel-node-agent
  namespace: observability
spec:
  selector:
    matchLabels:
      app: otel-node-agent
  template:
    metadata:
      labels:
        app: otel-node-agent
    spec:
      initContainers:
        - name: init-storage-perms
          image: busybox:1.37
          command:
            - sh
            - -c
            - chown -R 10001:10001 /var/lib/otelcol/supervisor && chmod 0700 /var/lib/otelcol/supervisor
          securityContext:
            runAsUser: 0
            runAsGroup: 0
          volumeMounts:
            - name: supervisor-state
              mountPath: /var/lib/otelcol/supervisor
      containers:
        - name: supervisor
          image: registry.example.com/observability/otel-opamp-supervisor:0.166.0
          args: ["--config=/etc/otel/supervisor.yaml"]
          securityContext:
            runAsNonRoot: true
            runAsUser: 10001
            runAsGroup: 10001
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: config
              mountPath: /etc/otel
              readOnly: true
            - name: supervisor-state
              mountPath: /var/lib/otelcol/supervisor
      volumes:
        - name: config
          configMap:
            name: otel-supervisor-config
        - name: supervisor-state
          hostPath:
            path: /var/lib/otelcol/supervisor
            type: DirectoryOrCreate
```

## What Breaks When Two Pods Share Storage or `instance_id`

Never attach a shared `ReadWriteMany` PVC to multiple Supervisor replicas, and never hardcode one static `agent::instance_id` across a fleet.

```mermaid
sequenceDiagram
    participant A as Pod A Supervisor
    participant FS as Shared storage dir
    participant B as Pod B Supervisor
    participant S as OpAMP Server
    A->>FS: Write persistent_state.yaml (ID-1) and effective.yaml (port 51945)
    A->>S: Connect with ID-1
    B->>FS: Read ID-1 (no file lock) and overwrite effective.yaml (port 51951)
    B->>S: Connect with duplicate ID-1
    Note over A,FS: Pod A Collector restarts and reads Pod B effective.yaml
    Note over A,B: Same netns hits 409 Conflict, while separate pods hit connection refused
```

### Shared `storage::directory` (for example, an RWX PVC)

The v0.166.0 Supervisor uses no file locking (`flock`). State files are overwritten with `os.WriteFile`, and `agent.log` is truncated with `O_TRUNC`.

In my local reproduction with Pod A and Pod B pointing at the same directory:

1. Pod A (PID `55484`) wrote `effective.yaml` pointing its Collector at `ws://127.0.0.1:51945/v1/opamp` with `instance_uid: 01a23bb4-13e7-7cbd-b712-a87974646815`.
2. Pod B (PID `55574`) read the same `persistent_state.yaml`, connected to the OpAMP server with the duplicate UUID, and overwrote `effective.yaml` with `ws://127.0.0.1:51951/v1/opamp` and `ppid: 55574`.
3. When Pod A's Collector later restarted, it read Pod B's `effective.yaml` and tried dialing Pod B's local OpAMP port. Because [`startOpAMPServer`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L895-L899) permits only one Collector connection, `agent.log` looped on `409 Conflict` while Pod A stayed unhealthy:

```text
{"level":"error","caller":"opampextension@v0.166.0/logger.go:26","msg":"Server responded with status=409 Conflict","otelcol.component.id":"opamp","client":"ws"}
{"level":"error","caller":"opampextension@v0.166.0/logger.go:26","msg":"Connection failed (websocket: bad handshake), will retry.","otelcol.component.id":"opamp","client":"ws"}
```

Across separate Kubernetes pods on a shared RWX PVC, Pod B's random `opamp_server_port` is not open in Pod A's network namespace at all, so Pod A's Collector loops on `connection refused`. Worse, if the OpAMP server reassigns Pod B via `AgentIdentification`, Pod B overwrites `persistent_state.yaml` underneath Pod A, causing both pods to steal each other's IDs on later restarts.

### Separate storage, same pinned `agent::instance_id`

Hardcoding a static UUID in a shared ConfigMap (or baking `persistent_state.yaml` into a VM or container image) causes every replica to claim the same `instance_uid`. Behavior depends on the server, per the [OpAMP specification's duplicate detection rules](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md#duplicate-websocket-connections):

- **Server without duplicate detection:** Pod 2 silently overwrites Pod 1 in the server registry. In my local run with two Supervisors pinned to `018feed6-905b-7aa6-ba37-b0eec565de03`, `/agents` listed only **1 agent** (`active_conn_id: 2`, `connections_seen: 2`) for two live pods, mixing their health, config status, and `service.instance.id` telemetry.
- **Spec-compliant server with duplicate detection:** The server sends `AgentIdentification.new_instance_uid` to Pod 2. In my local run, Pod 2 received `01a23bb4-9ba9-7534-a879-adc8183f0cc9`, persisted it to its own `persistent_state.yaml`, and restarted its Collector cleanly. Note that if Pod 2 runs on `emptyDir` with a hardcoded `agent::instance_id`, it loses the reassigned UUID on restart and collides again every time it restarts.

| Misconfiguration | Local impact | OpAMP server and telemetry impact | Fix |
|---|---|---|---|
| Shared RWX PVC across replicas | `effective.yaml` clobbered, `409 Conflict` or `connection refused`, `agent.log` truncated | Duplicate `instance_uid`; reassigned IDs overwrite each other | Use `StatefulSet` with per-pod RWO PVCs |
| Static `agent::instance_id` across replicas | None on disk | Registry overwrite or `AgentIdentification` churn; colliding `service.instance.id` | Omit `agent::instance_id` and persist generated UUIDv7 |
| Baked `persistent_state.yaml` in golden image | Same as static `instance_id` | Every clone boots with template's UUID | Exclude `storage::directory` from built images |

## Verify Persistence Across Restarts and Outages

Test persistence in staging (or locally with release binaries) before relying on it during an incident:

1. **Confirm state files and `instance_id` after the first `APPLIED` config:**

```bash
kubectl -n observability exec otel-gateway-0 -- ls -la /var/lib/otelcol/supervisor
kubectl -n observability exec otel-gateway-0 -- cat /var/lib/otelcol/supervisor/persistent_state.yaml
kubectl -n observability exec otel-gateway-0 -- \
  grep -n -C 1 -E "instance_uid|service\.instance\.id" /var/lib/otelcol/supervisor/effective.yaml
```

2. **Block or stop the OpAMP server, then restart the pod:**

```bash
kubectl -n observability delete pod otel-gateway-0
kubectl -n observability wait --for=condition=Ready pod/otel-gateway-0 --timeout=60s
```

3. **Confirm cached config runs during the outage:** the Supervisor log must report the exact same `id` on the `"Supervisor starting"` line, and the Collector OTLP HTTP receiver (`4318`) must immediately accept requests:

```bash
kubectl -n observability logs otel-gateway-0 | grep "Supervisor starting"

# In another terminal, forward the Collector OTLP HTTP port from the pod:
kubectl -n observability port-forward pod/otel-gateway-0 4318:4318

curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST -H 'Content-Type: application/json' \
  -d '{"resourceLogs":[]}' \
  http://127.0.0.1:4318/v1/logs
```

```text
200
```

4. **Restore the OpAMP server and verify reconnect.** In my local v0.166.0 run, the Supervisor reconnected with its original UUIDv7, matching `service.instance.id`, and persisted `APPLIED` status and hash:

```text
2026/12/03 11:38:30 CONNECT conn=1
2026/12/03 11:38:30 MSG conn=1 id=01a23bb2-9691-764d-b8cd-aa174d21940e seq=0 svc_inst_id=01a23bb2-9691-764d-b8cd-aa174d21940e status=RemoteConfigStatuses_APPLIED hash=fc5a4337cb44 healthy=true eff_bytes=3016
```

Because `last_remote_config_hash` already matched, the server did not need to re-push the config, and the fleet registry stayed at one agent.

Preserving `storage::directory` also keeps Collector self-telemetry clean in your backend: when Collectors export metrics and logs over OTLP to [OneUptime](https://oneuptime.com/docs/telemetry/open-telemetry), a stable `service.instance.id` keeps per-Collector series and alerts continuous across rollouts instead of fragmenting them on every restart.

If a pod fails before reaching the OpAMP server at all, see [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view). For crash-restart backoff and shutdown behavior, see [How to Configure the OpAMP Supervisor to Manage Collector Lifecycle](https://oneuptime.com/blog/post/2026-02-06-opamp-supervisor-collector-lifecycle-auto-restart/view).

## Production Checklist

| Check | Why |
|---|---|
| `StatefulSet` uses per-pod RWO `volumeClaimTemplates` (never RWX) | Isolates state files and prevents local port and ID collisions |
| `DaemonSet` `hostPath` sets ownership via `initContainer` or host setup | Kubernetes does not apply `fsGroup` to `hostPath` volumes |
| `runAsUser: 10001`, `runAsGroup: 10001`, `fsGroup: 10001` set for PVCs | Matches the v0.166.0 Supervisor image user and avoids `permission denied` |
| `agent::passthrough_logs: true` enabled | Avoids unbounded `agent.log` growth on small PVCs and exposes `kubectl logs` |
| `agent::automatic_config_rollback: true` enabled | Persists `last_working_remote_config.dat` for recovery across restarts |
| `agent::instance_id` unset unless seeding a unique UUID per pod | Prevents ULID validation errors and duplicate-ID collisions |
| `storage::directory` excluded from container and VM images | Stops clones from sharing `persistent_state.yaml` |
| `startup_fallback_configs` paired with persistent storage | Covers brand-new nodes/PVCs during outages before any config is cached |
