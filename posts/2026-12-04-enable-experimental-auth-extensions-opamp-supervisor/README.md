# How to Enable Experimental Authentication Extensions in the OpAMP Supervisor

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, Authentication, Security, Observability

Description: Enable opampsupervisor.Extensions in OpAMP Supervisor v0.153.0+ to wire oauth2client, bearertokenauth, and basic_auth across WebSocket and HTTP.

You want the OpenTelemetry [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor) to authenticate to your OpAMP control plane using OAuth2 client credentials, a rotating Kubernetes projected token file, or file-backed Basic Auth instead of baking a long-lived secret into static `server::headers`.

So you add an `extensions:` block and set `server::auth` in `supervisor.yaml`, restart the Supervisor, and immediately get stopped at startup:

```text
2026/12/04 09:06:58 failed to create supervisor: extensions are configured but the "opampsupervisor.Extensions" feature gate is not enabled; enable it with --feature-gates=opampsupervisor.Extensions
```

Support for Collector authentication extensions inside the Supervisor was one of the longest-running OpAMP requests (tracked across [opentelemetry-collector-contrib#32762](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32762), [opentelemetry-collector-contrib#41756](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/41756), and [opentelemetry-collector-contrib#47690](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47690)). It landed in **v0.153.0** via PRs [#47732](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/47732) and [#48360](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/48360), guarded behind the alpha feature gate `opampsupervisor.Extensions`.

Enabling the gate is the easy part. Running it safely in production means knowing which extensions are actually compiled into the stock Supervisor binary, how the Supervisor adapts `http.RoundTripper` to WebSocket vs HTTP transports, how token rotation behaves during an identity provider outage, and why leaving a static `Authorization` header in `server::headers` creates a silent credential fallback bug.

All CLI outputs, startup errors, wire headers, and rotation traces below were reproduced locally with the official **v0.166.0** `opampsupervisor` and `otelcol-contrib` Linux release binaries against local mock HTTP/WebSocket OpAMP and OAuth2 token servers, verified against the pinned **v0.166.0** Supervisor source and **opamp-go v0.25.0**. Both the OpAMP Supervisor and the `opampsupervisor.Extensions` feature gate are **alpha**, so re-check release notes on upgrades.

## Supervisor Extensions vs Collector Extensions

Before touching `supervisor.yaml`, keep one boundary straight: top-level `extensions:` inside `supervisor.yaml` run inside the **Supervisor process** for the Supervisor's own control-plane operations (such as authenticating to the upstream OpAMP server). They are completely separate from extensions configured for the managed Collector in `agent::config_files` or remote configs.

- **Supervisor `extensions:`**: Declared in `supervisor.yaml`, hosted by the Supervisor's minimal `component.Host`, gated by `--feature-gates=opampsupervisor.Extensions`, and referenced by `server::auth`.
- **Collector `extensions:`**: Declared in local Collector files or pushed by the OpAMP server (for example `health_check`, `pprof`, or `oauth2client` used by an OTLP exporter). For how to add those without breaking the injected `opamp` extension, see [How to Keep the OpAMP Extension When Adding Collector Extensions Locally](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view).

Also note that the Supervisor config has **no `service:` section**. Every extension declared under top-level `extensions:` in `supervisor.yaml` is started automatically.

## How the Feature Gate and Startup Pipeline Work

You can verify the gate's exact identifier and default state directly from the Supervisor binary:

```bash
opampsupervisor --help
```

On **v0.166.0**, `-opampsupervisor.Extensions` is disabled by default:

```text
Usage of opampsupervisor:
  -config string
    	Path to a supervisor configuration file
  -feature-gates value
    	Comma-delimited list of feature gate identifiers. Prefix with '-' to disable the feature. '+' or no prefix will enable the feature. (default -confmap.enableMergeAppendOption,-opampsupervisor.Extensions,-pdata.useProtoPooling,pkg.confighttp.PrioritizeNewKeepalive,-pkg.configmiddleware.CustomTCPRouting,-service.AllowNoPipelines,-service.partialReload,service.partialReloadReceivers,-service.profilesSupport,-telemetry.newPipelineTelemetry)
```

Notice the exact capitalization: `opampsupervisor.Extensions` (registered in [`internal/metadata/generated_feature_gates.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/internal/metadata/generated_feature_gates.go#L9-L15)), not the lowercase `supervisor.extensions` name mentioned in early design notes on `#47690`. Both `--feature-gates=opampsupervisor.Extensions` and `--feature-gates=+opampsupervisor.Extensions` enable it, and the flag is registered for both interactive runs ([`main.go:30`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/main.go#L29-L31)) and Windows services ([`supervisor_windows.go:72`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor_windows.go#L71-L73)).

Extension loading and auth binding happen across three distinct startup phases, which explains why different misconfigurations fail at different moments:

```mermaid
flowchart TD
    A["CLI start: --config + --feature-gates"] --> B["Phase 1: config.Load"]
    B --> B1["Resolve file: and env: providers"]
    B1 --> B2["extensions.Config.Unmarshal against Factories allowlist"]
    B2 -->|Unknown type or invalid key| ERR1["Exit: failed to load config"]
    B2 --> C["Phase 2: supervisor.NewSupervisor"]
    C --> C1{"len(extensions) > 0 and gate off?"}
    C1 -->|Yes| ERR2["Exit: opampsupervisor.Extensions gate required"]
    C1 -->|No| C2["confmap.Validate: server.auth exists + per-extension Validate"]
    C2 -->|Invalid ref or config| ERR3["Exit: error validating config"]
    C2 --> D["Phase 3: supervisor.Start"]
    D --> D1["Create and Start extensions in lexicographic ID order"]
    D1 -->|Start error| RB["Rollback started extensions in reverse order and exit"]
    D1 --> D2["Start healthcheck, load state, run Collector bootstrap"]
    D2 --> D3["startOpAMPClient: MakeHeadersFunc asserts extensionauth.HTTPClient"]
    D3 -->|Not HTTPClient| ERR4["Exit: extension does not implement extensionauth.HTTPClient"]
    D3 --> D4["Attach settings.HeaderFunc to opamp-go WS or HTTP client"]
```

Two timing details in [`supervisor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L259-L382) are worth knowing before you debug a failed rollout:

1. **Extensions start before the Collector and shut down last.** `Supervisor.Start` creates and starts extensions first in deterministic lexicographic `component.ID` order (rolling back already-started extensions in reverse order on failure). On shutdown ([`supervisor.go:2419-2427`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L2419-L2427)), extensions stop *after* the OpAMP client disconnects so disconnect messages can still authenticate, and *before* Supervisor self-telemetry closes.
2. **The `extensionauth.HTTPClient` check runs late.** Because `MakeHeadersFunc` is called inside `startOpAMPClient()` ([`supervisor.go:759-769`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L758-L769)), an extension that parses cleanly but does not implement `extensionauth.HTTPClient` (such as `nop` or `basic_auth` in server `htpasswd` mode) only fails *after* the Supervisor runs its one-shot Collector bootstrap check. If bootstrap itself times out before reaching `startOpAMPClient`, see [How to Debug an OpAMP Supervisor Bootstrap Timeout Before the Collector Connects](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view).

## Which Extensions Are Bundled in the Stock Supervisor Binary

The Supervisor does **not** dynamically load arbitrary Collector extensions. Instead, [`supervisor/extensions/factories.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/extensions/factories.go#L20-L37) compiles a small, curated allowlist to keep the binary lean (enforced by a 40 MiB stripped binary size test in [`e2e_test.go:4322`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/e2e_test.go#L4320-L4362); the v0.166.0 Linux amd64 release binary is 30.7 MiB).

In **v0.166.0**, exactly four extension factories are compiled into the official binary:

| Extension Type | Source Package | Usable in `server::auth`? | Live Credential Rotation Without Restart | Notes in v0.166.0 |
|---|---|---|---|---|
| `oauth2client` | `extension/oauth2clientauthextension` | Yes (`extensionauth.HTTPClient`) | Yes for `client_credentials` (re-reads `client_id_file` and `client_secret_file` on token mint; refreshes tokens using `expiry_buffer`); `jwt-bearer` reads `client_certificate_key_file` once at startup | Supports `client_credentials` and RFC 7523 `jwt-bearer` grants; sets `Authorization: Bearer ...` |
| `bearertokenauth` | `extension/bearertokenauthextension` | Yes (`extensionauth.HTTPClient`) | Yes (watches `filename` via `fsnotify` and reloads automatically) | Configurable `header` and `scheme`; supports `retry_on_failure` and `wait_for_token_file` |
| `basic_auth` (alias `basicauth`) | `extension/basicauthextension` | Only with `client_auth:` | Yes (watches `username_file` and `password_file` for changes) | Renamed from `basicauth` to `basic_auth` in [PR #52753](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52753); `basicauth` still works via `DeprecatedAlias()`. Fails `server::auth` if configured with `htpasswd:` |
| `nop` | `go.opentelemetry.io/collector/extension/extensiontest` | No | N/A | Testing and smoke-checking the `opampsupervisor.Extensions` gate only |

Every other Collector extension is **absent** from the stock binary, including `headers_setter`, `oidc`, `sigv4auth`, `googleclientauth`, `azureauth`, and `filestorage`. Trying to configure one fails immediately during `config.Load`:

```text
2026/12/04 09:06:58 failed to load config: decoding failed due to the following error(s):

'extensions' unknown extension type "headers_setter" for id "headers_setter"
```

If you need an auth extension outside that table, you have two choices: request upstream inclusion against [opentelemetry-collector-contrib#47690](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/47690), or compile a custom Supervisor distribution that adds your factory to `extensions.Factories()`.

### Note on the `basic_auth` Rename in v0.166.0

In **v0.166.0**, `basicauthextension` changed its canonical component type from `basicauth` to `basic_auth` ([PR #52753](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/52753)). The Supervisor's `Factories()` registers any factory's `DeprecatedAlias()` automatically ([`factories.go:30-34`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/extensions/factories.go#L30-L34)), and we verified live that both `basic_auth/controlplane` and `basicauth/controlplane` produce identical `Authorization: Basic ...` headers. For new configurations on v0.166.0+, use `basic_auth` so you do not get caught when the deprecated alias is eventually removed.

## How Auth Extensions Work Across WebSocket and HTTP Transports

Collector auth extensions expose `extensionauth.HTTPClient`, which wraps an `http.RoundTripper`. That fits plain HTTP clients cleanly, but `opamp-go` uses `gorilla/websocket`, whose `Dialer.DialContext` only accepts an `http.Header` map rather than an `http.RoundTripper` (tracked in [opentelemetry-collector#10864](https://github.com/open-telemetry/opentelemetry-collector/issues/10864)).

To reuse existing auth extensions without modifying them, the Supervisor copies the adapter pattern from `extension/opampextension` in [`supervisor/extensions/auth.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/extensions/auth.go#L17-L83):

1. `MakeHeadersFunc` wraps a synthetic `headerCaptureRoundTripper` inside `authExt.RoundTripper(hcrt)`.
2. Every time `opamp-go` invokes `settings.HeaderFunc(h)`, the closure builds a dummy `GET http://example.com` request carrying the cloned static headers, runs `rt.RoundTrip(dummyReq)`, captures the modified headers inside `hcrt.lastHeader`, and returns them to `opamp-go`.
3. `opamp-go` calls `HeaderFunc` on **both** transports, **but at very different frequencies**:

| Transport Scheme | Where `opamp-go` Calls `HeaderFunc` (v0.25.0) | When Refreshed Tokens Take Effect | Operational Implication |
|---|---|---|---|
| `http://` or `https://` | [`HTTPSender.prepareRequest()`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/httpsender.go#L408) on **every** OpAMP POST poll | Immediately on the next HTTP poll (zero disconnect) | `oauth2client` expiry refresh and `bearertokenauth` / `basic_auth` file rotations apply seamlessly |
| `ws://` or `wss://` | [`wsClient.tryConnectOnce()`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/wsclient.go#L287) **only** on initial Upgrade handshake and reconnects | On the next WebSocket reconnect | A healthy long-lived WebSocket never re-runs `HeaderFunc` mid-stream; if your server enforces short JWT lifetimes, the server must close the socket (or push `OpAMPConnectionSettings`) to trigger reconnect and token refresh |

Here is the end-to-end token rotation and IdP outage recovery lifecycle on a WebSocket connection when using `oauth2client`:

```mermaid
sequenceDiagram
    participant Sup as OpAMP Supervisor (oauth2client)
    participant IdP as Identity Provider (/oauth2/token)
    participant Srv as OpAMP Server (wss://)
    participant Col as Managed Collector

    Sup->>IdP: 1. POST client_credentials
    IdP-->>Sup: 2. access_token=tok-v1
    Sup->>Srv: 3. WS Upgrade (Authorization: Bearer tok-v1)
    Srv-->>Sup: 4. 101 Switching Protocols
    Note over Sup,Col: Collector runs continuously across control-plane auth events

    Srv--xSup: 5. Server closes WS when tok-v1 expires
    Sup->>IdP: 6. HeaderFunc triggers refresh (POST client_credentials)
    alt IdP healthy
        IdP-->>Sup: 7a. access_token=tok-v2
        Sup->>Srv: 8a. Reconnect WS Upgrade (Authorization: Bearer tok-v2)
        Srv-->>Sup: 9a. 101 Switching Protocols
    else IdP outage (HTTP 503)
        IdP-->>Sup: 7b. 503 temporarily_unavailable
        Note over Sup: auth.go logs error, returns base headers without Authorization
        Sup->>Srv: 8b. Reconnect WS Upgrade (no Authorization header)
        Srv-->>Sup: 9b. 401 Unauthorized (opamp-go retries with backoff)
        Sup->>IdP: 10b. Next backoff attempt after IdP recovers
        IdP-->>Sup: 11b. access_token=tok-v2
        Sup->>Srv: 12b. Reconnect WS Upgrade (Authorization: Bearer tok-v2)
        Srv-->>Sup: 13b. 101 Switching Protocols
    end
```

When we ran this exact sequence live against **v0.166.0** with `oauth2client/opamp` (`expiry_buffer: 10s`, mock IdP returning `expires_in: 1`), a static non-auth header `X-Fleet-Region: us-east-1`, and a mock WebSocket OpAMP server requiring `Bearer `, here is what crossed the wire and appeared in the Supervisor logs:

```text
[IDP #1] POST /oauth2/token auth=Basic b3BhbXAtc3VwZXJ2aXNvcjpzdXBlci1zZWNyZXQ= body=grant_type=client_credentials&scope=opamp%3Aagent
[WS-OPAMP #1] Upgrade Authorization='Bearer tok-v1' X-Fleet-Region='us-east-1'
[IDP #2] POST /oauth2/token auth=Basic b3BhbXAtc3VwZXJ2aXNvcjpzdXBlci1zZWNyZXQ= body=grant_type=client_credentials&scope=opamp%3Aagent
[IDP #3] POST /oauth2/token auth=None body=client_id=opamp-supervisor&client_secret=super-secret&grant_type=client_credentials&scope=opamp%3Aagent
[WS-OPAMP #2] Upgrade Authorization='' X-Fleet-Region='us-east-1'
[IDP #4] POST /oauth2/token auth=Basic b3BhbXAtc3VwZXJ2aXNvcjpzdXBlci1zZWNyZXQ= body=grant_type=client_credentials&scope=opamp%3Aagent
[WS-OPAMP #3] Upgrade Authorization='Bearer tok-v2' X-Fleet-Region='us-east-1'
```

During the IdP `503` outage (`[IDP #2]` and `[IDP #3]`, where `golang.org/x/oauth2` automatically tried both Basic and form-body client authentication before failing), the Supervisor stayed up, kept the Collector running, logged the exact auth error, and reconnected as soon as the IdP recovered:

```text
2026-12-04T09:09:00.730Z	error	supervisor	extensions/auth.go:79	Error while performing round-trip for authentication.	{"error": "failed to get security token from token endpoint (endpoint \"http://127.0.0.1:38935/oauth2/token\"): oauth2: \"temporarily_unavailable\""}
2026-12-04T09:09:00.731Z	error	supervisor	supervisor/supervisor.go:731	Failed to connect to the OpAMP server	{"error": "websocket: bad handshake"}
2026-12-04T09:09:00.731Z	error	supervisor.opamp-client	client/wsclient.go:300	Server responded with status=401 Unauthorized
2026-12-04T09:09:00.731Z	error	supervisor.opamp-client	client/wsclient.go:352	Connection failed (websocket: bad handshake), will retry.
```

On HTTP polling (`http://` or `https://`), live file rotation is even smoother. With `bearertokenauth` pointing at a token file (`filename: /var/run/secrets/...`), atomically replacing the file (`os.replace`, matching how Kubernetes updates projected secrets) triggered an immediate `refresh token` log and the next HTTP OpAMP POST switched tokens with zero reconnect:

```text
[HTTP-OPAMP #1] POST /v1/opamp Authorization='Bearer file-token-v1' X-Env='staging'
2026-12-04T09:08:48.084Z	info	supervisor	bearertokenauthextension@v0.166.0/bearertokenauth.go:110	refresh token	{"filename": "/tmp/opamp-e2e-n4htjo0t/bearer.token"}
[HTTP-OPAMP #2] POST /v1/opamp Authorization='Bearer file-token-v2' X-Env='staging'
```

## Production Configurations for Each Bundled Auth Extension

All three configurations below follow the Supervisor's schema: `server::auth` is a **plain component ID string** (`type` or `type/name`), there is **no `service:` section**, and credentials are loaded from files so rotation does not require restarting the Supervisor.

### 1. OAuth2 Client Credentials (`oauth2client`)

For the `client_credentials` grant, use `client_id_file` and `client_secret_file` rather than `${env:...}` so rotating IdP client secrets on disk takes effect on the next token fetch (note: if you use the RFC 7523 `urn:ietf:params:oauth:grant-type:jwt-bearer` grant instead, `oauth2client` loads `client_certificate_key_file` once at extension creation, so rotating the JWT signing key requires a Supervisor restart):

```yaml
# /etc/otel/supervisor.yaml
server:
  endpoint: wss://opamp.example.com/v1/opamp
  auth: oauth2client/controlplane
  headers:
    X-Fleet-Region:
      - us-east-1
  tls:
    ca_file: /etc/otel/certs/opamp-ca.crt

capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true
  reports_heartbeat: true
  reports_own_metrics: true

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /usr/local/bin/otelcol-contrib

telemetry:
  logs:
    encoding: console

extensions:
  oauth2client/controlplane:
    token_url: https://idp.example.com/oauth2/default/v1/token
    grant_type: client_credentials
    client_id_file: /etc/otel/secrets/oauth-client-id
    client_secret_file: /etc/otel/secrets/oauth-client-secret
    scopes:
      - opamp:agent
    endpoint_params:
      audience: https://opamp.example.com
    timeout: 5s
    expiry_buffer: 30s
    tls:
      ca_file: /etc/otel/certs/idp-ca.crt
```

### 2. File-Backed Bearer Token (`bearertokenauth`)

Ideal for Kubernetes projected ServiceAccount tokens or Vault Agent / SPIRE token files mounted on disk. Setting `retry_on_failure` and `wait_for_token_file: true` prevents startup races if an init sidecar writes the token file a few seconds after container start:

```yaml
# /etc/otel/supervisor.yaml
server:
  endpoint: https://opamp.example.com/v1/opamp
  auth: bearertokenauth/k8s
  tls:
    ca_file: /etc/otel/certs/opamp-ca.crt

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /usr/local/bin/otelcol-contrib

extensions:
  bearertokenauth/k8s:
    scheme: Bearer
    header: Authorization
    filename: /var/run/secrets/opamp/token
    wait_for_token_file: true
    retry_on_failure:
      enabled: true
      interval: 1s
      max_retries: 30
```

### 3. File-Backed Basic Auth (`basic_auth`)

Always configure `client_auth:` (never `htpasswd:`, which puts `basic_auth` into server-authenticator mode):

```yaml
# /etc/otel/supervisor.yaml
server:
  endpoint: wss://opamp.example.com/v1/opamp
  auth: basic_auth/controlplane
  tls:
    ca_file: /etc/otel/certs/opamp-ca.crt

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /usr/local/bin/otelcol-contrib

extensions:
  basic_auth/controlplane:
    client_auth:
      username_file: /etc/otel/secrets/opamp-username
      password_file: /etc/otel/secrets/opamp-password
```

## Passing the Feature Gate in CLI, systemd, and Kubernetes

The `opampsupervisor.Extensions` gate is controlled solely through CLI flags; there is no YAML key or environment variable built into `cmd/opampsupervisor` to flip it.

### Interactive CLI and systemd

```bash
opampsupervisor \
  --config=/etc/otel/supervisor.yaml \
  --feature-gates=opampsupervisor.Extensions
```

In a systemd unit file:

```ini
[Unit]
Description=OpenTelemetry OpAMP Supervisor
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=otelcol
Group=otelcol
ExecStart=/usr/local/bin/opampsupervisor \
  --config=/etc/otel/supervisor.yaml \
  --feature-gates=opampsupervisor.Extensions
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

If you installed the Supervisor via the official `.deb` or `.rpm` package, `/lib/systemd/system/opampsupervisor.service` sources `OPAMP_OPTIONS` from `/etc/opampsupervisor/opampsupervisor.conf`, so you can append `--feature-gates=opampsupervisor.Extensions` to `OPAMP_OPTIONS` there instead of editing the packaged unit file.

### Kubernetes Deployment (Official Release Container Image)

The official release container image (`ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-opampsupervisor:0.166.0`) defines `ENTRYPOINT ["opampsupervisor"]` and runs as non-root UID `10001`. Note that the official release image ships only the Supervisor binary, so in Kubernetes you either build an image containing both `opampsupervisor` and your Collector distribution (such as `otelcol-contrib`) or copy the Collector binary in via an `initContainer`. Pass `--feature-gates=opampsupervisor.Extensions` in `args:` and mount credentials as projected files (avoid `subPath:` mounts, which block kubelet atomic symlink updates for live rotation):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: otel-opamp-supervisor
  namespace: observability
spec:
  replicas: 2
  selector:
    matchLabels:
      app: otel-opamp-supervisor
  template:
    metadata:
      labels:
        app: otel-opamp-supervisor
    spec:
      serviceAccountName: otel-opamp-supervisor
      containers:
        - name: supervisor
          image: ghcr.io/example/opampsupervisor-with-otelcol:0.166.0
          args:
            - --config=/etc/otel/supervisor.yaml
            - --feature-gates=opampsupervisor.Extensions
          volumeMounts:
            - name: config
              mountPath: /etc/otel
              readOnly: true
            - name: opamp-token
              mountPath: /var/run/secrets/opamp
              readOnly: true
            - name: state
              mountPath: /var/lib/otelcol/supervisor
      volumes:
        - name: config
          configMap:
            name: opamp-supervisor-config
        - name: opamp-token
          projected:
            sources:
              - serviceAccountToken:
                  path: token
                  audience: opamp-control-plane
                  expirationSeconds: 3600
        - name: state
          emptyDir: {}
```

## Five Subtle Production Pitfalls to Avoid

### 1. Never Leave a Static `Authorization` Header in `server::headers`

When both `server::headers` and `server::auth` are configured, `opamp-go` passes a clone of `server::headers` into `HeaderFunc`. All three bundled extensions call `.Set(...)` on the auth header (`token.SetAuthHeader`, `req2.Header.Set`, `newRequest.SetBasicAuth`), so during normal operation the auth extension overwrites any colliding `Authorization` header while preserving non-colliding headers like `X-Fleet-Region`.

**The catch shows up when the auth extension fails at runtime.** Look at [`supervisor/extensions/auth.go:78-82`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/extensions/auth.go#L78-L82):

```go
if _, err := rt.RoundTrip(dummyReq); err != nil {
	logger.Error("Error while performing round-trip for authentication.", zap.Error(err))
	return h
}
return hcrt.lastHeader
```

If you leave an old static `Authorization` header inside `server::headers` during a migration to `oauth2client`, and the IdP returns `503`, `MakeHeadersFunc` logs an error and returns the untouched `server::headers` map. We verified this live on **v0.166.0**:

```text
[WS-OPAMP #1] Upgrade Authorization='Bearer tok-v1' X-Fleet-Region='us-east-1'
[WS-OPAMP #2] Upgrade Authorization='Bearer tok-v2' X-Fleet-Region='us-east-1'
... IdP returns 503 ...
[WS-OPAMP #3] Upgrade Authorization='Bearer static-should-be-overwritten' X-Fleet-Region='us-east-1'
```

If that stale static token has not been revoked yet, the Supervisor silently authenticates with a legacy credential instead of failing closed with `401`. Remove all credential headers from `server::headers` the moment you switch to `server::auth`, and keep only non-secret routing metadata there.

### 2. Understand How `server::auth` Interacts with `OpAMPConnectionSettings`

If `capabilities::accepts_opamp_connection_settings: true` is enabled, [`onOpampConnectionSettings`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go#L1119-L1128) explicitly preserves `Auth: s.config.Server.Auth` when the server pushes a new `DestinationEndpoint` or `Headers`:

- **Endpoint migrations work cleanly:** Moving agents to a regional OpAMP endpoint keeps your `oauth2client`, `bearertokenauth`, or `basic_auth` extension active automatically.
- **Server-pushed `Authorization` headers lose to `server::auth`:** Because `startOpAMPClient()` re-attaches `settings.HeaderFunc` on top of the server-pushed `Headers`, your local auth extension overwrites any server-pushed header with the same name. Do not combine server-driven `Authorization` header rotation with a local `server::auth` extension targeting the same header.
- **Patch to v0.165.0+ before combining both:** On Supervisor releases `v0.119.0` through `v0.164.0`, [GHSA-c35f-chp7-9chr](https://github.com/open-telemetry/opentelemetry-collector-contrib/security/advisories/GHSA-c35f-chp7-9chr) disabled TLS server verification after header-only `OpAMPConnectionSettings` updates, which can leak your auth extension's Bearer tokens to an on-path attacker. See [How to Preserve TLS Server Verification When OpAMP Connection Settings Change](https://oneuptime.com/blog/post/2026-12-03-opamp-preserve-tls-server-verification/view) for upgrade and audit steps.

### 3. Watch Out for Collector YAML Habits That Fail Decoding

Two habits copied from Collector exporter configs fail immediately in `supervisor.yaml`:

- **Nested `authenticator:` key:** Collector exporters write `auth: { authenticator: oauth2client }`, whereas the Supervisor expects a flat `component.ID` (`auth: oauth2client`). Using the nested map fails `config.Load` with `'server.auth' has invalid keys: authenticator`.
- **Top-level `service:` block:** Adding `service: { extensions: [oauth2client] }` fails `config.Load` with `'config.Supervisor' has invalid keys: service`.

### 4. Know `${env:...}` Expansion vs Extension-Native `*_file` Watching

`config.Load()` wires `fileprovider` and `envprovider` into `confmap` ([`supervisor/config/confmap.go:38-61`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go#L38-L61)), so `${env:OAUTH_CLIENT_SECRET}` and `${file:/path}` work in `supervisor.yaml`. However, `confmap` expands those references **once at startup**. If you want zero-downtime secret rotation without restarting the Supervisor (and disrupting its local watchdog link to the Collector), use the extension's native file fields (`filename`, `username_file`/`password_file`, `client_id_file`/`client_secret_file`) instead of `${env:...}` or `${file:...}`.

### 5. Plan for Alpha Gate Evolution

In `v0.153.0` through `v0.166.0`, `opampsupervisor.Extensions` has stage `alpha` and `To Version: N/A` ([`documentation.md`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/documentation.md)). When an OpenTelemetry feature gate eventually graduates from `alpha` to `beta` (enabled by default) and later `stable` (passing `--feature-gates=...` is deprecated and eventually rejected), keep your deployment arguments synced with release notes before upgrading Supervisor binaries.

## Choosing the Right Supervisor Authentication Strategy

Not every fleet needs the alpha `opampsupervisor.Extensions` feature gate. Use this decision flow to pick the simplest mechanism that fits your security model:

```mermaid
flowchart LR
    START["Need OpAMP Supervisor auth"] --> Q1{"Control plane uses mTLS client certs?"}
    Q1 -->|Yes| MTLS["Use server.tls cert_file/key_file or OpAMP CSR rotation (no feature gate)"]
    Q1 -->|No| Q2{"Static token or server-pushed OpAMPConnectionSettings headers enough?"}
    Q2 -->|Yes| STATIC["Use server.headers with v0.165.0+ TLS verification (no feature gate)"]
    Q2 -->|No| Q3{"Need OAuth2, watched bearer file, or watched basic_auth?"}
    Q3 -->|Yes| EXT["Enable --feature-gates=opampsupervisor.Extensions + server.auth"]
    Q3 -->|No| CUSTOM["Custom Go build registering extra factories or upstream PR"]
```

## Troubleshooting Startup and Runtime Auth Errors

Every error message below was reproduced directly against **opampsupervisor v0.166.0**:

| Observed Error Message | Startup Phase | Root Cause | Fix |
|---|---|---|---|
| `invalid value "<name>" for flag -feature-gates: no such feature gate "<name>"` | CLI (`flag.Parse`) | Misspelled or wrong-case gate name (for example `supervisor.extensions`) | Use exact capitalization: `--feature-gates=opampsupervisor.Extensions` |
| `extensions are configured but the "opampsupervisor.Extensions" feature gate is not enabled` | `NewSupervisor` | `extensions:` is non-empty, but `--feature-gates=opampsupervisor.Extensions` was omitted or explicitly disabled (`-opampsupervisor.Extensions`) | Pass `--feature-gates=opampsupervisor.Extensions` to `opampsupervisor` |
| `'extensions' unknown extension type "<name>" for id "<id>"` | `config.Load` | Extension is not in the hardcoded `Factories()` allowlist (for example `headers_setter`, `oidc`, `sigv4auth`) | Switch to `oauth2client`, `bearertokenauth`, or `basic_auth`, or build a custom Supervisor binary |
| `'server.auth' has invalid keys: authenticator` | `config.Load` | Used Collector exporter `auth: { authenticator: <id> }` syntax | Replace with flat `server: { auth: <id> }` string |
| `'config.Supervisor' has invalid keys: service` | `config.Load` | Copied Collector `service: { extensions: [...] }` block into `supervisor.yaml` | Remove `service:`; all top-level `extensions:` start automatically |
| `server.auth references "<id>" which is not configured under extensions` | `NewSupervisor` (`Validate`) | Typo in `server::auth` or missing matching key under `extensions:` | Match exact `type` or `type/name` between `server::auth` and `extensions:` |
| `extension "<id>" does not implement extensionauth.HTTPClient` | `Start` (`startOpAMPClient`) | `server::auth` points to `nop` or to `basic_auth` configured with `htpasswd:` instead of `client_auth:` | Point `server::auth` to a client-mode auth extension (`oauth2client`, `bearertokenauth`, or `basic_auth` with `client_auth:`) |
| `Error while performing round-trip for authentication.` followed by `Server responded with status=401 Unauthorized` (WS) or `invalid response from server: 401` (HTTP) | Runtime (`HeaderFunc`) | Token endpoint unreachable, wrong client secret/audience, or unreadable token file | Check IdP connectivity, `oauth2client::tls::ca_file`, scopes/audience, and remove any static `Authorization` header from `server::headers` |
| WebSocket never picks up rotated OAuth2 token or rotated token file | Runtime (`ws://`/`wss://`) | `HeaderFunc` only runs on WebSocket Upgrade handshakes, not over an already-open socket | Either switch to `https://` OpAMP polling, or have the OpAMP server close WebSockets on token expiry so `opamp-go` reconnects |

## Monitoring Supervised Collector Fleets in OneUptime

Separating control-plane authentication from telemetry ingestion keeps your fleet resilient: the OpAMP Supervisor authenticates to your control plane with short-lived `oauth2client` tokens or projected Kubernetes tokens and applies remote pipeline policies (alongside any pinned local compliance layers - see [How to Keep Local Compliance Settings from Being Overwritten by OpAMP](https://oneuptime.com/blog/post/2026-12-03-opamp-local-compliance-config-precedence/view)), while the managed OpenTelemetry Collectors stream traces, metrics, and logs over OTLP to [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry).

Because `MakeHeadersFunc` logs runtime token-refresh failures and keeps the Supervisor alive rather than crashing the pod, wire the Supervisor's own `telemetry::logs` and `telemetry::metrics` exporters to OneUptime as well. Alerting on log matches for `Error while performing round-trip for authentication.`, `Server responded with status=401 Unauthorized` (WebSocket), or `invalid response from server: 401` (HTTP) catches broken IdP secrets, expired audiences, or stale Kubernetes secret mounts long before your fleet stops receiving remote config updates.
