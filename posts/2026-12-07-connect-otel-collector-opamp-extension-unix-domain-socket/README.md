# How to Connect the Collector OpAMP Extension Through a Unix Domain Socket

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OpAMP, Linux, Observability, SRE

Description: Configure the OpenTelemetry Collector OpAMP extension over Unix domain sockets in v0.163.0+, with peer auth, systemd, Kubernetes, and UDS triage.

When an OpenTelemetry Collector runs beside a local OpAMP management daemon, sidecar proxy, or supervisor on the same host or Kubernetes Pod, wiring the two processes over loopback TCP (`ws://127.0.0.1:4320/v1/opamp`) creates avoidable operational friction:

1. **Port collisions and security noise**: Binding a localhost TCP port can clash with existing services and trigger endpoint detection policies that flag unexpected listeners.
2. **Weak same-host isolation**: Any process in the same host or Pod network namespace can connect to `127.0.0.1:4320` unless you bootstrap local TLS certificates or rotate shared secrets between two local processes.
3. **Restricted sandboxes**: Hardened Linux hosts and locked-down container environments sometimes prohibit inter-process TCP outright.

Starting in `opentelemetry-collector-contrib` [`v0.163.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.163.0) (via [PR #50667](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50667), verified through [`v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/releases/tag/v0.166.0)), the alpha OpAMP Agent Extension (`extension/opampextension`) supports dialing a local OpAMP server over a **Unix domain socket** (on Linux and macOS) or a **Windows named pipe** (`npipe`) under both `server.ws` and `server.http`.

## Release Support Matrix (Alpha Components)

Both `extension/opampextension` and `cmd/opampsupervisor` are **alpha** components, so check your exact release before rolling out UDS:

- **`open-telemetry/opamp-go` [`v0.25.0`](https://github.com/open-telemetry/opamp-go/releases/tag/v0.25.0)** ([PR #642](https://github.com/open-telemetry/opamp-go/pull/642), closing [#601](https://github.com/open-telemetry/opamp-go/issues/601)): Added `StartSettings.DialContext` on WebSocket and HTTP clients, `StartSettings.Listener` on the OpAMP server, and `ConnContext` plumbing so both transports expose `*net.UnixConn`.
- **`extension/opampextension` (`v0.163.0` to `v0.166.0`)**: Shipped `server.ws.socket` and `server.http.socket` (typed as `confignet.AddrConfig`). Works today against any local OpAMP server built on `opamp-go v0.25.0+` (such as a custom local control-plane agent or mTLS-bridging sidecar).
- **`cmd/opampsupervisor` (`v0.166.0`)**: Still serves its local Collector link over loopback TCP (`ws://127.0.0.1:{SupervisorPort}/v1/opamp`). Serving the Supervisor's local endpoint over UDS with kernel peer-credential checks is tracked in open issue [#50603](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50603) and open [PR #51815](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51815).

Watch out for one naming difference if you read the original issue [#50603](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50603): the initial draft proposed a flat `unix_socket` key, but the shipped schema in `v0.163.0` through `v0.166.0` uses a nested `socket` block (`socket.transport` and `socket.endpoint`). Putting `unix_socket:` in your Collector YAML fails config decoding immediately with `'server.ws' has invalid keys: unix_socket`.

## Loopback TCP vs Unix Domain Sockets for Local OpAMP

Moving local OpAMP traffic off `127.0.0.1` onto an `AF_UNIX` filesystem socket shifts access control from the network stack to the Linux VFS and kernel credentials:

```mermaid
flowchart LR
    subgraph TCP["Loopback TCP (Legacy Local Link)"]
        C1["Collector opampextension"] -->|"ws://127.0.0.1:4320/v1/opamp"| LO["Loopback Interface (127.0.0.1:4320)"]
        OTHER["Any Process in Host or Pod NetNS"] -.->|"Can reach port unless TLS/auth added"| LO
        LO --> S1["Local OpAMP Server"]
    end

    subgraph UDS["Unix Domain Socket (v0.163.0+)"]
        C2["Collector opampextension"] -->|"AF_UNIX dial /run/otelcol/opamp.sock"| FS["Socket File (mode 0660, dir 0750)"]
        UNAUTH["Unprivileged UID Outside Group"] -.->|"Kernel rejects with EACCES"| FS
        FS -->|"SO_PEERCRED (UID, GID, PID)"| S2["Local OpAMP Server"]
    end
```

| Dimension | Loopback TCP (`127.0.0.1:port`) | Unix Domain Socket (`socket.transport: unix`) |
| :--- | :--- | :--- |
| Port allocation | Consumes a local TCP port; can collide with other daemons | Zero TCP or UDP ports opened |
| Access boundary | Reachable by every process in the same network namespace | Governed by parent directory traversal + POSIX socket file mode (`0600` or `0660`) |
| Peer identity | None at transport layer without local mTLS or tokens | Kernel-vouched UID, GID, and PID via `SO_PEERCRED` (Linux) or UID via `LOCAL_PEERCRED` (macOS) |
| Host security / EDR impact | New TCP listener can trigger host firewall or EDR alerts | Standard local IPC file; no network listener registered |
| Sandbox compatibility | Fails where inter-process TCP is blocked | Works with loopback/TCP blocked, provided shared directory is mounted |
| Local TLS requirement | Often requires local certs or `tls.insecure: true` | Plain `ws://` or `http://` works cleanly without TLS overhead |
| Windows equivalent | `127.0.0.1:port` | `socket.transport: npipe` (`\\.\pipe\opamp`) |

## How `opampextension` Dials a Unix Socket Under the Hood

Inspecting the pinned `v0.166.0` source in [`extension/opampextension/config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go) and [`extension/opampextension/opamp_agent.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go) shows how compact and deliberate the wiring is:

1. **Shared `confignet.AddrConfig` struct**: Both `server.ws` (`commonFields`) and `server.http` (`httpFields`, which embeds `commonFields`) expose `Socket *confignet.AddrConfig` from [`go.opentelemetry.io/collector/config/confignet` `v1.72.0`](https://github.com/open-telemetry/opentelemetry-collector/blob/config/confignet/v1.72.0/config/confignet/confignet.go). That gives you `socket.transport`, `socket.endpoint`, and an optional `socket.dialer.timeout`.
2. **Strict validation in `commonFields.Validate()`**:
   - `endpoint` is **still required** even when `socket` is set.
   - `socket.transport` must be `"unix"` or `"npipe"`; any other value (such as `"tcp"` or empty) is rejected.
   - `socket.endpoint` must be non-empty.
3. **Custom `DialContext` injection in `opampAgent.Start()`**:
   ```go
   if socket := o.cfg.Server.GetSocket(); socket != nil {
       settings.DialContext = func(ctx context.Context, _, _ string) (net.Conn, error) {
           return socket.Dial(ctx)
       }
   }
   ```
   Inside `opamp-go v0.25.0`, the WebSocket client assigns `settings.DialContext` to `gorilla/websocket`'s `dialer.NetDialContext`, and the HTTP client clones its `*http.Transport` and sets `transport.DialContext`. Both ignore the host and port from `OpAMPServerURL` and dial the configured Unix socket directly.
4. **Why `endpoint` is still required**: `endpoint` supplies three HTTP-layer fields that an `AF_UNIX` path cannot express: the **URL scheme** (`ws`/`wss` or `http`/`https`), the **request path** (typically `/v1/opamp`), and the **`Host` header**. Its host and port are never resolved or dialed. Even a synthetic URL like `ws://opamp-local.invalid:9999/v1/opamp` never triggers DNS lookup when `socket` is set; the extension dials the socket file and sends `Host: opamp-local.invalid:9999` on `/v1/opamp`.
5. **TLS and `headers`/`auth` behavior**: `OpAMPServer.GetTLSConfig()` only loads a `*tls.Config` when the `endpoint` scheme is `wss` or `https`. Using `ws://localhost/v1/opamp` or `http://localhost/v1/opamp` skips TLS automatically - you do not need `tls.insecure: true`. Conversely, if you leave `wss://` in `endpoint` while pointing at a plaintext UDS server, the client attempts a TLS handshake over the socket and fails with `tls: first record does not look like a TLS handshake`. Custom `headers` and `auth` extensions continue to inject HTTP request headers normally over the UDS connection.
6. **Server-side `*net.UnixConn` on both transports**: In `opamp-go v0.25.0`, `conn.Connection()` returns the underlying `*net.UnixConn` for **both** WebSocket (`wsConn.UnderlyingConn()`) and plain HTTP (captured via `http.Server.ConnContext`), so local servers can verify `SO_PEERCRED` regardless of which OpAMP transport you pick.

In production, this lets you isolate the local Collector-to-sidecar link over a Unix domain socket while keeping remote control-plane traffic on mTLS and shipping telemetry via OTLP/HTTP to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry):

```mermaid
flowchart LR
    APP["Applications (OTLP gRPC 4317 / HTTP 4318)"] -->|"Traces, Metrics, Logs"| COL["OpenTelemetry Collector (v0.166.0)"]
    COL -->|"otlp_http + x-oneuptime-token (HTTPS)"| OU["OneUptime OTLP Endpoint (https://oneuptime.com/otlp)"]
    COL -->|"opampextension dials AF_UNIX /run/otelcol/opamp.sock"| SOCK["Unix Domain Socket (mode 0660)"]
    SOCK -->|"Peer verified via SO_PEERCRED"| AGENT["Local OpAMP Agent / Sidecar"]
    AGENT -->|"Remote OpAMP over WSS + mTLS"| SRV["Upstream OpAMP Control Plane"]
```

### `opampextension` UDS Configuration Reference (`v0.166.0`)

Every validation error below was verified directly against `opampextension.NewFactory()` at `v0.166.0`:

| YAML Path | Type | Required | Behavior and Exact Validation Error on Misconfiguration |
| :--- | :--- | :--- | :--- |
| `server.ws.endpoint` or `server.http.endpoint` | `string` | Yes | Supplies scheme (`ws`/`http`), path (`/v1/opamp`), and `Host` header; host:port is ignored when `socket` is set. Missing: `opamp server endpoint must be provided`. |
| `server.{ws\|http}.socket.transport` | `string` | Yes (if `socket` set) | Must be `unix` or `npipe`. Invalid value (e.g., `tcp` or empty): `socket::transport must be "unix" or "npipe"`. |
| `server.{ws\|http}.socket.endpoint` | `string` | Yes (if `socket` set) | Filesystem socket path (e.g., `/run/otelcol/opamp.sock`). Empty: `socket::endpoint must be provided`. |
| `server.{ws\|http}.socket.dialer.timeout` | `duration` | No | Passed to `net.Dialer{Timeout: ...}` inside `confignet.AddrConfig.Dial(ctx)`. Default: no explicit dial timeout. |
| `server.{ws\|http}.tls` | `configtls.ClientConfig` | No | Ignored for `ws://` and `http://` schemes; loaded only when `endpoint` uses `wss://` or `https://`. |
| `server.{ws\|http}.headers` / `auth` | `map` / `component.ID` | No | Still attached to the WebSocket upgrade or HTTP POST over UDS. |
| `server.http.polling_interval` | `duration` | No | HTTP transport only. Defaults to `30s`; must be `>= 0`. |

## Configuring `opampextension` Over a Unix Domain Socket

### Production Collector Config (WebSocket Over UDS + OneUptime OTLP Export)

The following Collector configuration (`v0.166.0`, validated against `opampextension.NewFactory()`) connects `extensions.opamp` to a local Unix socket at `/run/otelcol/opamp.sock` while forwarding traces, metrics, and logs to OneUptime using the canonical `otlp_http` exporter:

```yaml
extensions:
  opamp:
    # Pin a UUIDv7 so identity stays stable across Collector restarts
    instance_uid: "0194b1a0-7e3c-7c4a-9f8e-3c1a2b4d5e6f"
    server:
      ws:
        # Scheme, path, and Host header only; host:port is not dialed when socket is set
        endpoint: ws://localhost/v1/opamp
        socket:
          transport: unix
          endpoint: /run/otelcol/opamp.sock
          dialer:
            timeout: 5s
    capabilities:
      reports_effective_config: true
      reports_health: true
      reports_available_components: true
      reports_heartbeat: true
    agent_description:
      non_identifying_attributes:
        deployment.environment.name: production

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128
  batch:
    send_batch_size: 1024
    timeout: 5s

exporters:
  otlp_http:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  extensions: [opamp]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http]
```

> **Note on OneUptime OTLP headers**: Do not set a manual `Content-Type` header under `exporters.otlp_http.headers`; the exporter sets `application/x-protobuf` automatically, which OneUptime's OTLP ingestion endpoint expects. For self-hosted OneUptime, replace `https://oneuptime.com/otlp` with `https://{your-oneuptime-host}/otlp`.

### Plain HTTP Polling Transport Over UDS

If your local OpAMP server only implements HTTP request/response (no WebSocket upgrade), switch `server.ws` to `server.http` with the exact same `socket` block:

```yaml
extensions:
  opamp:
    server:
      http:
        endpoint: http://localhost/v1/opamp
        polling_interval: 15s
        socket:
          transport: unix
          endpoint: /run/otelcol/opamp.sock
          dialer:
            timeout: 5s
```

Use WebSocket (`server.ws`) when you need low-latency server-initiated pushes (commands, config changes, heartbeat interval offers) over a persistent connection. Use HTTP (`server.http`) when your local daemon is strictly request-driven or sits behind an HTTP-only local proxy.

### What About the OpAMP Supervisor?

In `v0.166.0`, `cmd/opampsupervisor` still templates `endpoint: "ws://127.0.0.1:{{.SupervisorPort}}/v1/opamp"` in its generated `opampextension.yaml`. When [PR #51815](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51815) lands in a future release, the Supervisor will add `agent.opamp_server_socket` (mutually exclusive with `opamp_server_port`) and `agent.opamp_server_socket_mode` (default `"0600"`), automatically generating the exact `server.ws.socket` block shown above and verifying the spawned Collector's UID/PID via `SO_PEERCRED` / `LOCAL_PEERCRED`. Until that PR merges, use `server.{ws|http}.socket` directly with your own local `opamp-go v0.25.0+` agent or sidecar.

## Deploying Safely on Linux (`systemd`) and Kubernetes

Unix domain socket outages almost always trace back to three OS-level rules:

1. **Parent directory execute (`+x`) bit**: A client process needs execute (traverse) permission on **every directory** along the socket path, not just read+write (`rw`) on the `.sock` file itself.
2. **Socket path length (`sun_path`)**: The kernel `sockaddr_un.sun_path` buffer is fixed at **108 bytes on Linux** (107 usable characters plus NUL) and **104 bytes on macOS** (103 usable characters plus NUL). Keep paths short (for example `/run/otelcol/opamp.sock`, 23 bytes). Never bury a socket inside a deeply nested temp or container sub-path.
3. **Stale socket files**: If a server exits uncleanly (`SIGKILL` or OOMKill), the `.sock` inode remains on disk. New clients fail with `ECONNREFUSED`, and a restarted server fails to bind with `EADDRINUSE` unless it safely cleans up the dead socket first.

### Option 1: Hardened Linux Host with `systemd`

Create a shared group (`otelopamp`), run the local OpAMP daemon under a dedicated `opamp-local` user, and let `systemd` manage `/run/otelcol` with `RuntimeDirectory=` so the directory is recreated cleanly across reboots with `0750` permissions. The official `otelcol-contrib` `v0.166.0` package already runs as `User=otelcol-contrib` / `Group=otelcol-contrib`, so add that user to `otelopamp` via a drop-in rather than changing its primary user:

```bash
sudo groupadd --system otelopamp
sudo useradd --system --no-create-home --shell /usr/sbin/nologin --gid otelopamp opamp-local
sudo usermod --append --groups otelopamp otelcol-contrib
```

Local OpAMP server unit (`/etc/systemd/system/opamp-local.service`):

```ini
[Unit]
Description=Local OpAMP UDS Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=opamp-local
Group=otelopamp
RuntimeDirectory=otelcol
RuntimeDirectoryMode=0750
UMask=0007
ExecStart=/usr/local/bin/opamp-uds-server \
  -socket /run/otelcol/opamp.sock \
  -mode 0660 \
  -path /v1/opamp
Restart=on-failure
RestartSec=2s
NoNewPrivileges=true
ProtectSystem=strict
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Collector unit drop-in (`/etc/systemd/system/otelcol-contrib.service.d/opamp-uds.conf`):

```ini
[Unit]
After=opamp-local.service
Requires=opamp-local.service

[Service]
SupplementaryGroups=otelopamp
```

Because `opamp-local.service` uses `Type=simple`, `otelcol-contrib` may dial once before `bind()` completes during boot; `opampextension`'s `opamp-go` client retries automatically with backoff until `/run/otelcol/opamp.sock` is ready.

### Option 2: Non-Root Kubernetes Multi-Container Pod

The official `otel/opentelemetry-collector-contrib:0.166.0` container image is built `FROM scratch` and runs as non-root `USER 10001:10001` (with no shell binaries inside). To connect it over UDS to a local OpAMP sidecar running under a different non-root UID (for example `20001`), mount an in-memory `emptyDir` at `/run/otelcol` in both containers and assign a shared Pod-level `fsGroup`:

```mermaid
flowchart TD
    POD["Pod securityContext (fsGroup: 10001, runAsNonRoot: true)"] --> VOL["emptyDir Volume (medium: Memory, mounted at /run/otelcol)"]
    VOL -->|"Mounted r/w, dir group 10001 (setgid)"| SIDE["Local OpAMP Sidecar (UID 20001, GID 10001)"]
    VOL -->|"Mounted r/w, dir group 10001"| COL["otelcol-contrib:0.166.0 (UID 10001, GID 10001)"]
    SIDE -->|"1. Binds /run/otelcol/opamp.sock and chmod 0660"| SOCK["/run/otelcol/opamp.sock (20001:10001, srw-rw----)"]
    COL -->|"2. Traverses /run/otelcol (+x) and dials opamp.sock (rw via GID 10001)"| SOCK
    SOCK -->|"3. Kernel attaches SO_PEERCRED (UID=10001, GID=10001)"| SIDE
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-collector-opamp-uds
  namespace: observability
spec:
  replicas: 1
  selector:
    matchLabels:
      app: otel-collector-opamp-uds
  template:
    metadata:
      labels:
        app: otel-collector-opamp-uds
    spec:
      securityContext:
        runAsNonRoot: true
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      volumes:
        - name: opamp-uds
          emptyDir:
            medium: Memory
            sizeLimit: 8Mi
        - name: collector-config
          configMap:
            name: otel-collector-config
      containers:
        - name: opamp-local-agent
          image: ghcr.io/your-org/opamp-local-agent:1.0.0
          args:
            - "-socket=/run/otelcol/opamp.sock"
            - "-mode=0660"
            - "-path=/v1/opamp"
          securityContext:
            runAsUser: 20001
            runAsGroup: 10001
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: opamp-uds
              mountPath: /run/otelcol
        - name: otelcol
          image: otel/opentelemetry-collector-contrib:0.166.0
          args:
            - "--config=/etc/otelcol-contrib/config.yaml"
          env:
            - name: ONEUPTIME_TOKEN
              valueFrom:
                secretKeyRef:
                  name: oneuptime-ingestion
                  key: token
          securityContext:
            runAsUser: 10001
            runAsGroup: 10001
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: opamp-uds
              mountPath: /run/otelcol
            - name: collector-config
              mountPath: /etc/otelcol-contrib/config.yaml
              subPath: config.yaml
              readOnly: true
```

### Permission and Security Context Matrix

| Deployment Model | Parent Dir Mode | Socket Mode | Server UID:GID | Collector UID:GID | Recommended Peer Check |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Same-UID process pair (e.g., parent/child) | `0700` | `0600` | `10001:10001` | `10001:10001` | `SO_PEERCRED` UID + PID match |
| Cross-UID Linux `systemd` services | `0750` (`opamp-local:otelopamp`) | `0660` | `opamp-local:otelopamp` | `otelcol-contrib` (supplementary `otelopamp`) | `SO_PEERCRED` allowlist Collector UID |
| Cross-UID Kubernetes Pod (`emptyDir`) | `2777` / `3777` (`tmpfs` + `fsGroup: 10001` setgid) | `0660` | `20001:10001` | `10001:10001` | `SO_PEERCRED` allowlist UID `10001` (enforces isolation beyond `0660`) |
| World-writable socket (anti-pattern) | `0755` | `0666` | Any | Any | **Avoid**: defeats filesystem isolation |

## End-to-End Verification in 30 Seconds

Before wiring a full control plane, verify your Collector's UDS handshake locally with a minimal `opamp-go v0.25.0` server and a portable diagnostic script.

### 1. Minimal Go OpAMP-Over-UDS Verification Server

This single-file Go server handles safe stale-socket cleanup (it probes whether another server is actively listening before unlinking, and refuses to delete non-socket files), sets `0660` permissions, confirms the server-side `*net.UnixConn`, and logs incoming `AgentToServer` messages:

```go
package main

import (
	"context"
	"errors"
	"flag"
	"fmt"
	"io/fs"
	"log"
	"net"
	"net/http"
	"os"
	"os/signal"
	"path/filepath"
	"strconv"
	"syscall"
	"time"

	"github.com/google/uuid"
	"github.com/open-telemetry/opamp-go/protobufs"
	"github.com/open-telemetry/opamp-go/server"
	servertypes "github.com/open-telemetry/opamp-go/server/types"
)

func safeRemoveStaleSocket(path string) error {
	info, err := os.Lstat(path)
	if errors.Is(err, fs.ErrNotExist) {
		return nil
	}
	if err != nil {
		return fmt.Errorf("stat existing path %q: %w", path, err)
	}
	if info.Mode()&fs.ModeSocket == 0 {
		return fmt.Errorf("refusing to remove non-socket path %q (mode %s)", path, info.Mode())
	}
	// Probe first so we never clobber a running server's live socket.
	conn, err := net.DialTimeout("unix", path, 200*time.Millisecond)
	if err == nil {
		_ = conn.Close()
		return fmt.Errorf("another process is actively listening on %q", path)
	}
	return os.Remove(path)
}

func main() {
	socketPath := flag.String("socket", "/run/otelcol/opamp.sock", "Unix domain socket path")
	socketModeStr := flag.String("mode", "0660", "Octal permission mode for the socket file")
	listenPath := flag.String("path", "/v1/opamp", "HTTP/WebSocket OpAMP path")
	flag.Parse()

	parsedMode, err := strconv.ParseUint(*socketModeStr, 8, 32)
	if err != nil || parsedMode == 0 || parsedMode > 0o777 {
		log.Fatalf("invalid octal -mode %q (expected e.g. 0660)", *socketModeStr)
	}
	socketMode := fs.FileMode(parsedMode)

	if err := os.MkdirAll(filepath.Dir(*socketPath), 0o750); err != nil {
		log.Fatalf("create socket directory: %v", err)
	}
	if err := safeRemoveStaleSocket(*socketPath); err != nil {
		log.Fatalf("cleanup stale socket: %v", err)
	}

	ln, err := net.Listen("unix", *socketPath)
	if err != nil {
		log.Fatalf("listen unix %q: %v", *socketPath, err)
	}
	if err := os.Chmod(*socketPath, socketMode); err != nil {
		_ = ln.Close()
		log.Fatalf("chmod socket %q: %v", *socketPath, err)
	}

	srv := server.New(nil)
	err = srv.Start(server.StartSettings{
		Listener:   ln,
		ListenPath: *listenPath,
		Settings: server.Settings{
			Callbacks: servertypes.Callbacks{
				OnConnecting: func(req *http.Request) servertypes.ConnectionResponse {
					log.Printf("incoming connection: method=%s path=%s host=%s upgrade=%s",
						req.Method, req.URL.Path, req.Host, req.Header.Get("Upgrade"))
					return servertypes.ConnectionResponse{
						Accept: true,
						ConnectionCallbacks: servertypes.ConnectionCallbacks{
							OnConnected: func(_ context.Context, conn servertypes.Connection) {
								_, isUnix := conn.Connection().(*net.UnixConn)
								log.Printf("connected: unix_conn=%t", isUnix)
							},
							OnMessage: func(_ context.Context, _ servertypes.Connection, msg *protobufs.AgentToServer) *protobufs.ServerToAgent {
								uid, _ := uuid.FromBytes(msg.InstanceUid)
								log.Printf("AgentToServer: uid=%s seq=%d caps=%d has_desc=%t has_health=%t has_effective_cfg=%t",
									uid.String(),
									msg.SequenceNum,
									msg.Capabilities,
									msg.AgentDescription != nil,
									msg.Health != nil,
									msg.EffectiveConfig != nil,
								)
								return &protobufs.ServerToAgent{InstanceUid: msg.InstanceUid}
							},
							OnConnectionClose: func(_ servertypes.Connection) {
								log.Printf("connection closed")
							},
						},
					}
				},
			},
		},
	})
	if err != nil {
		_ = ln.Close()
		log.Fatalf("start OpAMP server: %v", err)
	}
	log.Printf("OpAMP UDS server listening on %s (mode %04o, path %s)", *socketPath, socketMode, *listenPath)

	sigCh := make(chan os.Signal, 1)
	signal.Notify(sigCh, syscall.SIGINT, syscall.SIGTERM)
	<-sigCh

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := srv.Stop(ctx); err != nil {
		log.Printf("stop error: %v", err)
	}
	_ = os.Remove(*socketPath)
}
```

### 2. Verifying Kernel Peer Credentials on Linux (`SO_PEERCRED`)

Inside `OnConnected`, a Linux OpAMP daemon can extract the connecting Collector's kernel-vouched UID, GID, and PID directly from `conn.Connection()` with zero shared secrets:

```go
//go:build linux

package main

import (
	"fmt"
	"net"
	"syscall"
)

func readPeerCredentialsLinux(conn net.Conn) (uid, gid, pid int, err error) {
	uc, ok := conn.(*net.UnixConn)
	if !ok {
		return 0, 0, 0, fmt.Errorf("expected *net.UnixConn, got %T", conn)
	}
	raw, err := uc.SyscallConn()
	if err != nil {
		return 0, 0, 0, fmt.Errorf("obtain raw socket handle: %w", err)
	}
	var cred *syscall.Ucred
	var sockErr error
	if ctrlErr := raw.Control(func(fd uintptr) {
		cred, sockErr = syscall.GetsockoptUcred(int(fd), syscall.SOL_SOCKET, syscall.SO_PEERCRED)
	}); ctrlErr != nil {
		return 0, 0, 0, fmt.Errorf("control fd: %w", ctrlErr)
	}
	if sockErr != nil {
		return 0, 0, 0, fmt.Errorf("SO_PEERCRED: %w", sockErr)
	}
	return int(cred.Uid), int(cred.Gid), int(cred.Pid), nil
}
```

On macOS (`darwin`), use `unix.GetsockoptXucred(int(fd), unix.SOL_LOCAL, unix.LOCAL_PEERCRED)` instead; note that `LOCAL_PEERCRED` exposes the peer UID and groups, not the peer PID.

> **WebSocket vs. plain HTTP rejection note**: For WebSocket connections, rejecting an unauthorized peer inside `OnConnected` via `conn.Disconnect()` closes the socket before any messages are read. For plain HTTP connections (`server.http`), `httpConnection.Disconnect()` is a no-op returning `server.ErrInvalidHTTPConnection` and `OnMessage` still executes; if your server accepts plain HTTP over UDS, enforce `readPeerCredentialsLinux(conn.Connection())` inside `OnMessage` as well, or gate peers inside a custom `net.Listener.Accept()` wrapper before `http.Server` parses the request.

### 3. Portable Bash Diagnostic Script for UDS OpAMP Sockets

Because `otel/opentelemetry-collector-contrib:0.166.0` is `FROM scratch`, you cannot run `kubectl exec otelcol -- sh` inside the Collector container. Run this script on the Linux host, inside the sidecar container, or via an ephemeral debug container (`kubectl debug`) that mounts the shared `emptyDir` volume:

```bash
#!/usr/bin/env bash
set -euo pipefail

SOCKET_PATH="${1:-/run/otelcol/opamp.sock}"
OPAMP_PATH="${2:-/v1/opamp}"
OS_NAME="$(uname -s)"

echo "=== OpAMP Unix Domain Socket Diagnostics ==="
echo "Socket path : ${SOCKET_PATH}"
echo "OpAMP path  : ${OPAMP_PATH}"
echo "Host OS     : ${OS_NAME}"
echo

# 1. Check AF_UNIX sun_path byte limit (107 bytes on Linux, 103 bytes on macOS)
PATH_LEN="$(printf '%s' "${SOCKET_PATH}" | LC_ALL=C wc -c | tr -d ' ')"
if [[ "${OS_NAME}" == "Darwin" ]]; then
  MAX_LEN=103
else
  MAX_LEN=107
fi
echo "[1/5] Path length: ${PATH_LEN} bytes (max ${MAX_LEN} on ${OS_NAME})"
if (( PATH_LEN > MAX_LEN )); then
  echo "  FAIL: path exceeds AF_UNIX sun_path limit; bind/connect will fail with EINVAL."
  exit 1
fi

# 2. Check parent directory traversal and socket file presence
PARENT_DIR="$(dirname "${SOCKET_PATH}")"
echo "[2/5] Parent directory and socket stat:"
if [[ ! -d "${PARENT_DIR}" ]]; then
  echo "  FAIL: parent directory ${PARENT_DIR} does not exist (ENOENT)."
  exit 1
fi
ls -ld "${PARENT_DIR}"
if [[ ! -e "${SOCKET_PATH}" ]]; then
  echo "  FAIL: socket file does not exist (ENOENT). Start the local OpAMP server first."
  exit 1
fi
if [[ ! -S "${SOCKET_PATH}" ]]; then
  echo "  FAIL: ${SOCKET_PATH} exists but is NOT a Unix domain socket."
  ls -la "${SOCKET_PATH}"
  exit 1
fi
ls -la "${SOCKET_PATH}"

# 3. Check read/write permissions for the current user
echo "[3/5] Current user permission check ($(id -un), uid=$(id -u), gid=$(id -g)):"
if [[ -r "${SOCKET_PATH}" && -w "${SOCKET_PATH}" ]]; then
  echo "  OK: current user has read+write access to the socket."
else
  echo "  WARN: current user lacks read+write access (EACCES likely for this UID/GID)."
fi

# 4. Check whether an active process is listening on the socket
echo "[4/5] Kernel listener check:"
if command -v ss >/dev/null 2>&1; then
  if LISTENERS="$(ss -xlp 2>/dev/null | grep -F "${SOCKET_PATH}")"; then
    printf '%s\n' "${LISTENERS}"
  else
    echo "  WARN: socket exists on disk, but no active listener found in 'ss -xlp' (likely stale socket -> ECONNREFUSED)."
  fi
elif command -v lsof >/dev/null 2>&1; then
  if LISTENERS="$(lsof -U 2>/dev/null | grep -F "${SOCKET_PATH}")"; then
    printf '%s\n' "${LISTENERS}"
  else
    echo "  WARN: socket exists on disk, but no active listener found in 'lsof -U' (likely stale socket -> ECONNREFUSED)."
  fi
else
  echo "  INFO: neither 'ss' nor 'lsof' installed; skipping listener table check."
fi

# 5. Probe live WebSocket upgrade handshake over the Unix domain socket
echo "[5/5] Live UDS WebSocket upgrade probe via curl:"
if ! command -v curl >/dev/null 2>&1; then
  echo "  INFO: curl not installed; skipping live probe."
  exit 0
fi

set +e
PROBE_OUT="$(curl --http1.1 --silent --show-error --max-time 2 \
  --unix-socket "${SOCKET_PATH}" \
  -D - -o /dev/null \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  "http://localhost${OPAMP_PATH}" 2>&1)"
CURL_RC=$?
set -e

STATUS_LINE="$(printf '%s\n' "${PROBE_OUT}" | head -n 1 | tr -d '\r')"
if [[ "${STATUS_LINE}" == HTTP/*" 101"* ]]; then
  # An upgraded WebSocket stays open until --max-time closes it (curl exit 28).
  echo "  Response: ${STATUS_LINE}"
  echo "  OK: OpAMP WebSocket endpoint accepted upgrade over Unix domain socket."
elif (( CURL_RC != 0 )); then
  echo "  FAIL (curl exit ${CURL_RC}):"
  printf '  %s\n' "${PROBE_OUT}"
  exit 1
else
  echo "  Response: ${STATUS_LINE}"
  echo "  INFO: Socket is reachable and responded with HTTP (verify path, auth headers, or HTTP-only OpAMP mode)."
fi
```

When the socket is healthy, step 5 prints:

```text
[5/5] Live UDS WebSocket upgrade probe via curl:
  Response: HTTP/1.1 101 Switching Protocols
  OK: OpAMP WebSocket endpoint accepted upgrade over Unix domain socket.
```

And if the local OpAMP server was killed by `SIGKILL` or OOMKill leaving a stale `.sock` file behind, step 4 flags no active listener and step 5 exits with `curl: (7) Failed to connect to localhost port 80 after 0 ms: Couldn't connect to server`.

## Troubleshooting UDS OpAMP Connection Failures

When the Collector fails to start or logs `Failed to connect to the OpAMP server`, follow this triage tree:

```mermaid
flowchart TD
    START["Collector OpAMP UDS Connection Fails"] --> STAGE{"Fails at startup config load or runtime connect?"}
    STAGE -->|"Startup config decode/validate"| CFG{"Check exact error text"}
    CFG -->|"'server.ws' has invalid keys: unix_socket"| FIX1["Replace unix_socket with nested socket (transport: unix, endpoint: path)"]
    CFG -->|"opamp server endpoint must be provided"| FIX2["Keep endpoint: ws://localhost/v1/opamp alongside socket block"]
    CFG -->|"socket::transport must be unix or npipe"| FIX3["Set socket.transport: unix (never tcp)"]
    STAGE -->|"Runtime OnConnectFailed log"| ERR{"Inspect dial / handshake error"}
    ERR -->|"malformed ws or wss URL / unsupported protocol scheme unix"| FIX4["Use ws:// or http:// in endpoint and move path into socket.endpoint"]
    ERR -->|"no such file or directory (ENOENT)"| FIX5["Start OpAMP server first and verify shared volume or RuntimeDirectory"]
    ERR -->|"connection refused (ECONNREFUSED)"| FIX6["Check ss -xlp; remove stale .sock file and restart server cleanly"]
    ERR -->|"permission denied (EACCES)"| FIX7["Verify dir +x (0750/0770), socket 0660, and matching group or fsGroup"]
    ERR -->|"invalid argument (EINVAL)"| FIX8["Shorten socket path below 107 bytes (Linux) or 103 bytes (macOS)"]
    ERR -->|"first record does not look like a TLS handshake"| FIX9["Change endpoint scheme from wss:// or https:// to ws:// or http://"]
```

### Exact Failure Symptoms, Root Causes, and Fixes

All error strings below were reproduced live against `extension/opampextension` `v0.166.0` and `opamp-go` `v0.25.0`:

| Exact Error Message | Root Cause | Fix |
| :--- | :--- | :--- |
| `'server.ws' has invalid keys: unix_socket` | Used the early draft key name from issue #50603 instead of the shipped `confignet.AddrConfig` block | Replace `unix_socket: /path` with `socket: { transport: unix, endpoint: /path }` |
| `opamp server endpoint must be provided` | Configured `socket:` without keeping `server.ws.endpoint` (or `server.http.endpoint`) | Set `endpoint: ws://localhost/v1/opamp` (or `http://localhost/v1/opamp`) |
| `socket::transport must be "unix" or "npipe"` | Set `socket.transport: tcp` or omitted `socket.transport` | Set `socket.transport: unix` on Linux/macOS (`npipe` on Windows) |
| `malformed ws or wss URL` (WS) or `unsupported protocol scheme "unix"` (HTTP) | Put `unix:///run/otelcol/opamp.sock` in `endpoint` instead of using the `socket:` block (passes `Validate()`, fails at runtime) | Keep `ws://localhost/v1/opamp` or `http://localhost/v1/opamp` in `endpoint` and move the socket path into `socket.endpoint` |
| `dial unix /run/otelcol/opamp.sock: connect: no such file or directory` | Server has not bound the socket yet, wrong path, or containers do not share the same `emptyDir` | Verify startup order (`Requires=`/`After=` or retry backoff) and matching mount paths |
| `dial unix .../opamp.sock: connect: connection refused` / `bind: address already in use` | Stale `.sock` file left on disk after a server crash (`SIGKILL` / OOMKill) | Confirm no listener in `ss -xlp`, safely unlink the dead socket before `net.Listen("unix", path)`, and restart |
| `dial unix .../opamp.sock: connect: permission denied` | Missing directory `+x` bit, socket mode `0600` owned by a different UID, or missing `fsGroup` / `SupplementaryGroups` | Use `0750` directory + `0660` socket + shared group (`SupplementaryGroups` on systemd, `fsGroup` in Kubernetes) |
| `dial unix ...: connect: invalid argument` or `bind: invalid argument` | Socket path exceeds the kernel `AF_UNIX` `sun_path` limit (107 chars Linux, 103 chars macOS) | Move socket to a short runtime path such as `/run/otelcol/opamp.sock` |
| `tls: first record does not look like a TLS handshake` | `endpoint` uses `wss://` or `https://` while the local UDS listener serves plaintext WS/HTTP | Switch `endpoint` to `ws://localhost/v1/opamp` or `http://localhost/v1/opamp` (or enable TLS on the UDS listener) |

## Related Reading

If you are building out a production OpAMP-managed Collector fleet, these companion guides cover adjacent failure modes:

- [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view)
- [How to Keep the OpAMP Extension When Adding Collector Extensions Locally](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view)
- [How to Preserve TLS Server Verification When OpAMP Connection Settings Change](https://oneuptime.com/blog/post/2026-12-03-opamp-preserve-tls-server-verification/view)
- [How to Enable Experimental Authentication Extensions in the OpAMP Supervisor](https://oneuptime.com/blog/post/2026-12-04-enable-experimental-auth-extensions-opamp-supervisor/view)
- [Verify Server-Requested Heartbeat Intervals in the OTel OpAMP Extension](https://oneuptime.com/blog/post/2026-12-07-verify-server-requested-heartbeat-intervals-opamp-extension/view)

## Summary

- **Pin `v0.163.0` or newer (`v0.166.0` verified)**: `extension/opampextension` supports Unix domain sockets via `server.ws.socket` and `server.http.socket` (`transport: unix`, `endpoint: /run/otelcol/opamp.sock`), backed by `opamp-go v0.25.0`. Keep an eye on [PR #51815](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51815) for native `cmd/opampsupervisor` UDS support.
- **Keep both `endpoint` and `socket`**: `endpoint` (`ws://localhost/v1/opamp` or `http://localhost/v1/opamp`) supplies the scheme, request path, and `Host` header, while `socket` controls the `AF_UNIX` dial target.
- **Lock down permissions instead of ports**: Place the socket in a short path under `/run/otelcol` (`<= 107` bytes on Linux), protect it with `0750` directory + `0660` socket permissions (or `0600` for same-UID pairs), share a Pod `fsGroup` in Kubernetes, and verify peers in the local server with `SO_PEERCRED`.
- **Keep telemetry flowing cleanly**: Pair your UDS-managed Collector with `otlp_http` pointed at [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp` with `x-oneuptime-token`) so control-plane transport hardening never disrupts trace, metric, or log ingestion.
