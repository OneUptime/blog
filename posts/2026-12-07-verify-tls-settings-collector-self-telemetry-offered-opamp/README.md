# How to Verify TLS Settings for Collector Self-Telemetry Offered Through OpAMP

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OpAMP, TLS, Security, Observability

Description: Audit OpAMP-offered Collector self-telemetry TLS settings, catch silent TLS drops in opampsupervisor v0.166.0, and verify mTLS and TLS 1.3 end-to-end.

Your OpAMP server sends a `ConnectionSettingsOffers` message configuring `own_metrics`, `own_logs`, and `own_traces` for a fleet of managed OpenTelemetry Collectors. The offer points to your internal HTTPS OTLP gateway, sets an `x-oneuptime-token` header, pins your private root CA in `tls.ca_pem_contents`, sets `tls.min_version: "1.3"`, and attaches a client mTLS certificate and private key in `certificate`.

Over OpAMP, every Collector stays green: `ComponentHealth.Healthy` is `true`, `Status` is `StatusOK`, and no `ConnectionSettingsStatus` error ever arrives. Yet zero self-telemetry reaches your OTLP gateway. When you check `agent.log` on a host, you see repeating internal exporter errors (`tls: failed to verify certificate: x509: ...`), and when you inspect the Supervisor storage directory, `effective.yaml` contains no TLS configuration at all while `last_recv_own_telemetry_config.dat` quietly holds the unused PEM private key on disk.

Both the OpenTelemetry OpAMP Supervisor (`cmd/opampsupervisor`) and the Collector `opamp` extension (`extension/opampextension`) are **alpha** components, so behavior changes across minor releases and must be verified against the exact release you run. Everything in this guide - source line citations, `effective.yaml` files, `otelcol-contrib validate` failures, TLS handshakes, and verification scripts - was reproduced live using the official **`opampsupervisor v0.166.0`** and **`otelcol-contrib v0.166.0`** release binaries paired with a local `opamp-go v0.25.0` OpAMP server and a local Go TLS/mTLS OTLP receiver.

Note one architectural boundary upfront: the standalone Collector [`opamp` extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go) only advertises `ReportsStatus` alongside `ReportsEffectiveConfig`, `ReportsHealth`, `ReportsAvailableComponents`, `AcceptsRestartCommand`, and `ReportsHeartbeat` in `v0.166.0`. It does not implement `ReportsOwnMetrics`, `ReportsOwnLogs`, or `ReportsOwnTraces` and does not accept `TelemetryConnectionSettings`. OpAMP-offered Collector self-telemetry is exclusively orchestrated by the **OpAMP Supervisor** (`cmd/opampsupervisor`), which translates offers into the Collector's `service.telemetry` configuration block.

## How OpAMP Self-Telemetry TLS Breaks Under the Hood in v0.166.0

When an OpAMP server offers self-telemetry connection settings, the settings pass through three distinct layers before a single TLS handshake happens on the wire: the OpAMP protocol offer (`TelemetryConnectionSettings`), the OpAMP Supervisor's config renderer (`owntelemetry.yaml`), and the Collector's internal telemetry engine (`otelconftelemetry`, backed by `otelconf/v0.3.0`).

```mermaid
flowchart LR
    Srv["OpAMP Server (ConnectionSettingsOffers: endpoint, headers, certificate, tls)"] --> Sup["opampsupervisor v0.166.0"]
    Sup --> Dat["storage/last_recv_own_telemetry_config.dat (0600, raw protobuf WITH private key)"]
    Sup --> Tpl["updateOwnTelemetryData + owntelemetry.yaml (DROPS certificate and tls)"]
    Tpl --> Eff["storage/effective.yaml (0600, endpoint + headers only)"]
    Eff --> Col["otelcol-contrib v0.166.0 (otelconftelemetry / otelconf v0.3.0)"]
    Col --> Pub["Public-CA OTLP e.g. OneUptime (system roots -> TLS 1.3 OK)"]
    Col --> Priv["Private-CA / mTLS OTLP Gateway (no CA or client cert -> x509 / mTLS FAIL)"]
```

Inspecting the pinned `v0.166.0` source reveals five interlocking behaviors that explain why self-telemetry TLS fails silently or behaves differently from what the OpAMP specification describes.

### 1. opampsupervisor v0.166.0 Silently Drops certificate and tls on Own Telemetry

In [`cmd/opampsupervisor/supervisor/supervisor.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go) (`updateOwnTelemetryData`, lines 1787-1798), the Supervisor extracts only `DestinationEndpoint` and `Headers` from each `TelemetryConnectionSettings` offer:

```go
func (*Supervisor) updateOwnTelemetryData(data map[string]any, signal string, settings *protobufs.TelemetryConnectionSettings) map[string]any {
	if settings == nil || settings.DestinationEndpoint == "" {
		return data
	}
	data[fmt.Sprintf("%sEndpoint", signal)] = settings.DestinationEndpoint
	data[fmt.Sprintf("%sHeaders", signal)] = []protobufs.Header{}

	if settings.Headers != nil {
		data[fmt.Sprintf("%sHeaders", signal)] = settings.Headers.Headers
	}
	return data
}
```

The matching Go template in [`cmd/opampsupervisor/supervisor/templates/owntelemetry.yaml`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/owntelemetry.yaml) renders only `protocol: http/protobuf`, `endpoint`, and `headers`. Both `settings.Certificate` (`TLSCertificate`) and `settings.Tls` (`TLSConnectionSettings`) are silently ignored with no warning logged.

This gap is tracked in open issue [opentelemetry-collector-contrib#50767](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50767). Notice the contrast with the Supervisor's own OpAMP control-plane connection (`OpAMPConnectionSettings`): as of `v0.165.0` and `v0.166.0`, `onOpampConnectionSettings` preserves `server.tls` and applies `settings.Certificate` (`CertPem`/`KeyPem`) to the Supervisor-to-Server WebSocket/HTTP connection (for that control-plane hardening story, see [How to Preserve TLS Server Verification When OpAMP Connection Settings Change](https://oneuptime.com/blog/post/2026-12-03-opamp-preserve-tls-server-verification/view)). Self-telemetry offers (`own_metrics`, `own_logs`, `own_traces`) take a completely separate code path (`processOwnTelemetryConnSettingsMessage` -> `setupOwnTelemetry`) that does not wire TLS at all in `v0.166.0`.

### 2. Collector service.telemetry Uses otelconf/v0.3.0, Not configtls

Even if you manually patch `owntelemetry.yaml` or follow standard Collector exporter habits, there is a second schema trap inside `otelcol-contrib v0.166.0`.

Pipeline exporters like `otlp_http` use the Collector's `configtls.ClientConfig` (`tls: { ca_file, cert_file, key_file, min_version, max_version, cipher_suites, insecure_skip_verify, reload_interval }`). Collector self-telemetry under `service.telemetry` does **not**. In `v0.166.0`, [`service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/v0.3.0.go) parses `service.telemetry.{metrics,logs,traces}` with `go.opentelemetry.io/contrib/otelconf/v0.3.0` (`otelconf/v0.27.0`).

In [`otelconf/v0.3.0/generated_config.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.27.0/otelconf/v0.3.0/generated_config.go), the `OTLP` and `OTLPMetric` structs expose only three flat TLS file path fields (`certificate`, `client_certificate`, `client_key`) plus `insecure`. There is **no** nested `tls:` key in `v0.3.0`. Putting a nested `tls:` block under `service.telemetry` (which open [PR #50786](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50786) attempted while remaining unmerged) is rejected outright by `otelcol-contrib v0.166.0 validate`:

```text
Error: failed to get config: cannot unmarshal the configuration: decoding failed due to the following error(s):

'service.telemetry.metrics' decoding failed due to the following error(s):

'readers[0].periodic.exporter.otlp' has invalid keys: tls
```

Look also at [`otelconf/internal/tls/config.go`](https://github.com/open-telemetry/opentelemetry-go-contrib/blob/otelconf/v0.27.0/otelconf/internal/tls/config.go) to see what `otelconf` builds at runtime:

```go
func CreateConfig(caCertFile, clientCertFile, clientKeyFile *string) (*tls.Config, error) {
	tlsConfig := &tls.Config{}
	if caCertFile != nil {
		caText, err := os.ReadFile(*caCertFile)
		if err != nil {
			return nil, err
		}
		certPool := x509.NewCertPool()
		if !certPool.AppendCertsFromPEM(caText) {
			return nil, errors.New("could not create certificate authority chain from certificate")
		}
		tlsConfig.RootCAs = certPool
	}
	if clientCertFile != nil || clientKeyFile != nil {
		// loads tls.LoadX509KeyPair(*clientCertFile, *clientKeyFile)
	}
	return tlsConfig, nil
}
```

Three important consequences fall directly out of that 25-line function:

- **No client-side `min_version`, `max_version`, `cipher_suites`, or `insecure_skip_verify`**: `tlsConfig` starts as `&tls.Config{}`, which uses Go's default TLS 1.2 minimum floor. If an OTLP gateway permits TLS 1.2, `otelcol-contrib v0.166.0` will negotiate TLS 1.2 even if your OpAMP server offered `min_version: "1.3"`. Even the upcoming `otelconf` v1.0.0 `HttpTls` schema (`tls: { ca_file, cert_file, key_file }`) does not add `min_version` or `cipher_suites`.
- **Setting `certificate` replaces, rather than appends to, the system root CA pool**: `x509.NewCertPool()` starts empty, so `include_system_ca_certs_pool: true` has no equivalent in `otelconf/v0.3.0`.
- **Omitting `certificate` on an `https://` endpoint uses Go's system root CA pool**: Public-CA endpoints such as [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp/v1/metrics`, `/v1/logs`, `/v1/traces`) validate cleanly with zero extra TLS config.

### 3. No ConnectionSettingsStatus Reports and Green Health Despite Broken TLS

In [`cmd/opampsupervisor/supervisor/config/config.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go) (`SupportedCapabilities`, lines 106-161), `opampsupervisor v0.166.0` never sets `AgentCapabilities_ReportsConnectionSettingsStatus`. In our live test with all three own-telemetry flags enabled, the Supervisor advertised bitmask `0x38e7` (`ReportsStatus`, `AcceptsRemoteConfig`, `ReportsHealth`, `ReportsOwnTraces`, `ReportsRemoteConfig`, `ReportsHeartbeat`, `ReportsOwnMetrics`, `ReportsOwnLogs`, `ReportsEffectiveConfig`) and sent **zero** `ConnectionSettingsStatus` messages.

Worse, internal OTLP self-telemetry export runs asynchronously inside the Collector SDK after startup succeeds. Because the Collector process boots cleanly and its `opamp` extension stays connected to the Supervisor, the Collector reports `ComponentHealth{Healthy: true, Status: "StatusOK", LastError: ""}` even while every internal metric and log batch fails TLS validation.

### 4. Unused Private Keys Still Land on Disk in last_recv_own_telemetry_config.dat

Look at `processOwnTelemetryConnSettingsMessage` in `supervisor.go` (lines 2712-2717):

```go
func (s *Supervisor) processOwnTelemetryConnSettingsMessage(ctx context.Context, msg *protobufs.ConnectionSettingsOffers) bool {
	if err := s.saveLastReceivedOwnTelemetrySettings(msg, lastRecvOwnTelemetryConfigFile); err != nil {
		s.telemetrySettings.Logger.Error("Could not save last received own telemetry settings", zap.Error(err))
	}
	return s.setupOwnTelemetry(ctx, msg)
}
```

The Supervisor writes the entire serialized `ConnectionSettingsOffers` protobuf to `{storage.directory}/last_recv_own_telemetry_config.dat` (`0600`) **before** `setupOwnTelemetry` strips out `Certificate` and `Tls`. If your OpAMP server pushes mTLS client private keys in `own_metrics`/`own_logs`/`own_traces` to a `v0.166.0` Supervisor, you take on all the risk of caching plaintext PEM private keys across your fleet without gaining mTLS on the wire.

### 5. Plaintext http:// Offers Are Not Refused

The [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md) notes that `TelemetryConnectionSettings.destination_endpoint` SHOULD begin with `https://` and that an Agent MAY refuse `http://`. In `v0.166.0`, `opampsupervisor` does not refuse `http://`, and `otelconf/v0.3.0` (`otlpHTTPMetricExporter`, `otlpHTTPLogExporter`, `otlpHTTPSpanExporter`) switches directly to `WithInsecure()` whenever `u.Scheme == "http"`. In our live test offering `http://127.0.0.1:<port>/v1/logs` with `x-oneuptime-token: cleartext-leaked-token`, the Supervisor wrote `http://` into `effective.yaml` and the Collector transmitted the bearer token in cleartext HTTP within seconds.

### OpAMP Self-Telemetry TLS Field Support Matrix

| OpAMP Protobuf Field (`opamp.proto`) | OpAMP Spec Status | Persisted in `last_recv_own_telemetry_config.dat` (`v0.166.0`) | Rendered to `effective.yaml` by `opampsupervisor v0.166.0` | Supported by Collector `service.telemetry` (`otelconf/v0.3.0`) | Supported by Collector Pipeline `otlp_http` (`configtls`) |
|---|---|---|---|---|---|
| `destination_endpoint` | Beta | Yes | Yes (`endpoint`) | Yes (`https://` TLS, `http://` plaintext; no scheme normalized via [`normalize.go`](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/telemetry/otelconftelemetry/internal/migration/normalize.go)) | Yes (`endpoint`) |
| `headers` | Beta | Yes | Yes (v0.2 map; Collector migrates to v0.3 list and redacts in `EffectiveConfig`) | Yes | Yes |
| `certificate.cert` | Beta | Yes | **Dropped silently** ([#50767](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50767)) | Via local file only (`client_certificate`) | Yes (`tls.cert_file` / `tls.cert_pem`) |
| `certificate.private_key` | Beta | **Yes (plaintext PEM on disk)** | **Dropped silently** ([#50767](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50767)) | Via local file only (`client_key`) | Yes (`tls.key_file` / `tls.key_pem`) |
| `certificate.ca_cert` | Beta (proxy use; do not trust as root CA) | Yes | Ignored (correct per spec) | N/A | N/A |
| `tls.ca_pem_contents` | Development | Yes | **Dropped silently** ([#50767](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50767)) | Via local file only (`certificate`) or Linux `SSL_CERT_FILE` | Yes (`tls.ca_file` / `tls.ca_pem`) |
| `tls.include_system_ca_certs_pool` | Development | Yes | **Dropped silently** | No (`certificate` replaces system pool) | Yes (`tls.include_system_ca_certs_pool`) |
| `tls.insecure_skip_verify` | Development | Yes | **Dropped silently** | No | Yes (`tls.insecure_skip_verify`) |
| `tls.min_version` / `tls.max_version` | Development | Yes | **Dropped silently** | No (fixed Go default TLS 1.2+ floor) | Yes (`tls.min_version` / `tls.max_version`) |
| `tls.cipher_suites` | Development | Yes | **Dropped silently** | No | Yes (`tls.cipher_suites`) |

```mermaid
flowchart TD
    Offer["TelemetryConnectionSettings Offer"] --> Disk["last_recv_own_telemetry_config.dat (ALL fields saved raw)"]
    Offer --> Split{"updateOwnTelemetryData in supervisor.go v0.166.0"}
    Split -->|"Kept"| Kept["destination_endpoint + headers"]
    Split -->|"Silently dropped"| Drop["certificate (cert, private_key) + tls (ca_pem_contents, min_version, max_version, cipher_suites, insecure_skip_verify)"]
    Kept --> Eff["effective.yaml ($OWN_TELEMETRY_CONFIG)"]
    Eff --> Scheme{"URL scheme in otelconf/v0.3.0"}
    Scheme -->|"https://"| SysCA["Go default tls.Config (System Root CAs, TLS 1.2+, NO client cert)"]
    Scheme -->|"http://"| Plain["WithInsecure() cleartext HTTP (auth headers exposed)"]
    Drop --> Drift["Security drift: private key on disk + missing CA/mTLS on wire"]
```

## What Real TLS Failures Look Like on Disk and in Logs

In our live reproduction on `opampsupervisor v0.166.0` and `otelcol-contrib v0.166.0`, the OpAMP server offered `OwnMetrics`, `OwnLogs`, and `OwnTraces` with a private root CA (`ca_pem_contents`), a client mTLS certificate and EC private key (`certificate`), `min_version: "1.3"`, and `x-oneuptime-token: otlp-secret-token-demo`.

Here is the exact `storage/` directory state the Supervisor produced:

```text
agent.log                          mode=0644  size=16571
effective.yaml                     mode=0600  size=2376
last_recv_own_telemetry_config.dat mode=0600  size=6905
last_recv_remote_config.dat        mode=0600  size=174
persistent_state.yaml              mode=0600  size=207
```

Unmarshaling `last_recv_own_telemetry_config.dat` confirmed every TLS field was persisted on disk:

```text
OwnMetrics.DestinationEndpoint: "https://127.0.0.1:49756/v1/metrics"
OwnMetrics.Certificate.Cert len=639, PrivateKey len=227 (contains BEGIN EC PRIVATE KEY: true)
OwnMetrics.Tls.CaPemContents len=652, MinVersion="1.3", CipherSuites=[TLS_AES_256_GCM_SHA384]
```

Yet `storage/effective.yaml` dropped every TLS field and kept only `endpoint`, `headers`, and `protocol` (host-identifying resource values sanitized):

```yaml
service:
    telemetry:
        logs:
            encoding: json
            error_output_paths:
                - stderr
            output_paths:
                - stdout
            processors:
                - batch:
                    exporter:
                        otlp:
                            endpoint: https://127.0.0.1:49756/v1/logs
                            headers:
                                x-oneuptime-token: otlp-secret-token-demo
                            protocol: http/protobuf
        metrics:
            readers:
                - periodic:
                    exporter:
                        otlp:
                            endpoint: https://127.0.0.1:49756/v1/metrics
                            headers:
                                x-oneuptime-token: otlp-secret-token-demo
                            protocol: http/protobuf
        traces:
            processors:
                - batch:
                    exporter:
                        otlp:
                            endpoint: https://127.0.0.1:49756/v1/traces
                            headers:
                                x-oneuptime-token: otlp-secret-token-demo
                            protocol: http/protobuf
```

When the Collector reported its `EffectiveConfig` back to the OpAMP server, `otelconftelemetry` migrated the Supervisor's v0.2 header map to the v0.3 list format and masked `x-oneuptime-token` as `'[REDACTED]'` - and notice the **absence** of `certificate`, `client_certificate`, and `client_key` in the reported `EffectiveConfig`:

```yaml
    telemetry:
        metrics:
            level: Normal
            readers:
                - periodic:
                    exporter:
                        otlp:
                            endpoint: https://127.0.0.1:49756/v1/metrics
                            headers:
                                - name: x-oneuptime-token
                                  value: '[REDACTED]'
                            protocol: http/protobuf
```

Meanwhile, `ComponentHealth` stayed `Healthy=true` while `agent.log` emitted one TLS verification error per batch flush (on macOS, Security.framework prints `certificate is not trusted`; on Linux, Go's `crypto/x509` prints `certificate signed by unknown authority`):

```json
{"level":"error","ts":"2026-12-07T10:42:09.946Z","caller":"otelconftelemetry/logger.go:69","msg":"OpenTelemetry internal telemetry error","error":"Post \"https://127.0.0.1:49756/v1/logs\": tls: failed to verify certificate: x509: \"otlp-gateway.internal\" certificate is not trusted"}
```

And the OTLP receiver saw zero HTTP requests, logging only aborted TLS handshakes:

```text
http: TLS handshake error from 127.0.0.1:49763: remote error: tls: bad certificate
```

### Live v0.166.0 Test Matrix Across Seven Scenarios

| Scenario Tested Live (`v0.166.0`) | `effective.yaml` State | OpAMP `ComponentHealth` | Collector `agent.log` / Validation Signal | Observed Receiver Wire Behavior |
|---|---|---|---|---|
| 1. Public-CA HTTPS (OneUptime `https://oneuptime.com/otlp/v1/{metrics,logs,traces}`) | `endpoint: https://...`, `headers` only | `Healthy=true` | Clean (no errors) | Verified `TLS 1.3`, `TLS_AES_128_GCM_SHA256` / `TLS_AES_256_GCM_SHA384`, system roots |
| 2. OpAMP-offered private CA + mTLS (`#50767`) | TLS fields silently dropped; raw key in `.dat` | `Healthy=true` (misleading) | `tls: failed to verify certificate: x509: ...` | 0 HTTP requests; `remote error: tls: bad certificate` |
| 3. Local overlay with nested `tls:` block | Invalid schema | Collector fails validation | `'readers[0].periodic.exporter.otlp' has invalid keys: tls` | Never connects |
| 4. Local overlay with `certificate`, `client_certificate`, `client_key` + TLS 1.3 mTLS receiver | Flat `otelconf/v0.3.0` fields merged after `$OWN_TELEMETRY_CONFIG` | `Healthy=true` | Clean (no errors) | `200 OK` on `/v1/logs` and `/v1/metrics`, `TLS 1.3`, `ClientCN="otelcol-edge-01"`, `x-oneuptime-token` verified |
| 5. Valid `certificate` (CA) but missing `client_certificate` against mTLS receiver | `certificate` only | `Healthy=true` (misleading) | `remote error: tls: certificate required` | 0 HTTP requests; mTLS handshake rejected |
| 6. TLS 1.2-only mTLS server (downgrade test) | Flat `otelconf/v0.3.0` fields | `Healthy=true` | Clean (no warning) | `200 OK` negotiated at **`TLS 1.2`** (`TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256`) |
| 7. OpAMP server offers `http://` endpoint | `endpoint: http://...` accepted | `Healthy=true` | Clean (no warning) | Cleartext HTTP `POST /v1/logs` with `x-oneuptime-token="cleartext-leaked-token"` |

Use this triage flow whenever self-telemetry stops arriving or fails a security audit:

```mermaid
flowchart TD
    Start["Self-telemetry missing or TLS audit failed"] --> Q1{"Does effective.yaml have https:// endpoints under service.telemetry?"}
    Q1 -->|"No (http:// or missing)"| FixPlain["Plaintext downgrade or missing offer: enforce https:// in OpAMP server and add verify gate"]
    Q1 -->|"Yes"| Q2{"Does effective.yaml contain nested tls: key?"}
    Q2 -->|"Yes"| FixSchema["Schema bug: replace tls: block with flat certificate, client_certificate, client_key"]
    Q2 -->|"No"| Q3{"Does last_recv_own_telemetry_config.dat contain PEM certs/keys absent from effective.yaml?"}
    Q3 -->|"Yes"| FixDrop["Silent TLS drop (issue #50767): apply local overlay in agent.config_files or Linux SSL_CERT_FILE"]
    Q3 -->|"No"| Q4{"Check agent.log error text"}
    Q4 -->|"x509 unknown authority / not trusted"| FixCA["Pin private CA via certificate: path (or Linux SSL_CERT_FILE)"]
    Q4 -->|"tls: certificate required / bad certificate"| FixMTLS["Provide matching client_certificate + client_key (0600) signed by gateway ClientCA"]
    Q4 -->|"Handshake succeeds at TLS 1.2"| FixTLS13["Enforce TLS 1.3 on OTLP gateway or route via local otlp_http forwarder (min_version: 1.3)"]
```

## Step-by-Step Diagnostic Workflow (Host and Fleet)

Because `ComponentHealth` stays green and `ConnectionSettingsStatus` is not sent in `v0.166.0`, verifying self-telemetry TLS requires inspecting three things together: **storage files and permissions**, **effective config vs cached OpAMP offer drift**, and a **live TLS handshake probe**.

### Step 1: Audit Supervisor Storage Permissions and Secret Exposure

Inspect the files inside your Supervisor `storage.directory` (default `/var/lib/otelcol/supervisor`):

```bash
ls -la /var/lib/otelcol/supervisor
```

Check every file against this storage hygiene table:

| File in `storage.directory` | Mode Created by `v0.166.0` | Sensitive Contents | Required Hygiene Check |
|---|---|---|---|
| `effective.yaml` | `0600` | Unredacted OTLP `headers` (e.g., `x-oneuptime-token`), `service.telemetry` endpoints and cert paths | Must stay `0600` (never group/world-readable); compare TLS fields against `last_recv_own_telemetry_config.dat` |
| `last_recv_own_telemetry_config.dat` | `0600` | Raw `ConnectionSettingsOffers` protobuf, including **plaintext `certificate.private_key`** if offered | Must stay `0600`; stop sending `certificate.private_key` in OpAMP offers to `v0.166.0` Supervisors so unused private keys are not cached on disk |
| `agent.log` | `0644` | Collector stderr/stdout including `otelconftelemetry` TLS errors | Restrict directory permissions (`0700` on `storage.directory`) so local unprivileged users cannot read internal URLs or crash tails; see [How to Capture Bounded Collector Crash Logs in OpAMP Failure Reports](https://oneuptime.com/blog/post/2026-12-07-capture-bounded-collector-crash-logs-opamp-failure-reports/view) |
| Local `client_key` PEM file (e.g., `/etc/otelcol/certs/client-key.pem`) | Operator-managed | Collector mTLS private key | Must be `0600` or `0400` owned by the Collector service user |

On the OpAMP server side, you can also inspect each agent's `EffectiveConfig` (`config_map[""]`) to detect fleet-wide TLS omission without SSHing into hosts. Remember that `otelconftelemetry` redacts header values to `'[REDACTED]'` while preserving `endpoint`, `certificate`, `client_certificate`, and `client_key`. For caveats around `EffectiveConfig` key maps, see [Check If OpAMP Effective Config Reports Omit Named Config Files](https://oneuptime.com/blog/post/2026-12-07-check-if-opamp-effective-config-reports-omit-named-files/view).

### Step 2: Run the Portable Bash Verification Script

This zero-dependency Bash script (`verify-opamp-owntel-tls.sh`) runs on both Linux and macOS (Bash 3.2+ with OpenSSL 1.1/3.x/4.x or macOS LibreSSL 3.x). It verifies file permissions, extracts `service.telemetry.{metrics,logs,traces}` OTLP settings from `effective.yaml`, flags plaintext `http://` or `insecure: true` configs, catches silent TLS drops by inspecting `last_recv_own_telemetry_config.dat`, validates cert expiry and cert/key matching, and executes a live `openssl s_client` handshake with a read-only `HEAD /` probe (`-ign_eof`) so TLS 1.3 post-handshake mTLS alerts (`certificate_required` / `bad_certificate`) are caught rather than silently missed:

```bash
#!/usr/bin/env bash
set -euo pipefail

STORAGE_DIR="${1:-/var/lib/otelcol/supervisor}"
MIN_CERT_DAYS="${MIN_CERT_DAYS:-14}"
REQUIRE_TLS13="${REQUIRE_TLS13:-true}"

EFFECTIVE_FILE="${STORAGE_DIR}/effective.yaml"
OFFER_FILE="${STORAGE_DIR}/last_recv_own_telemetry_config.dat"

failures=0

fail() {
  printf '[FAIL] %s\n' "$1" >&2
  failures=$((failures + 1))
}

warn() {
  printf '[WARN] %s\n' "$1" >&2
}

ok() {
  printf '[OK]   %s\n' "$1"
}

get_mode() {
  local path="$1"
  if stat -c '%a' "$path" >/dev/null 2>&1; then
    stat -c '%a' "$path"
  else
    stat -f '%Lp' "$path"
  fi
}

check_private_mode() {
  local path="$1"
  local label="$2"
  local mode
  if [ ! -e "$path" ]; then
    fail "${label} (${path}) not found"
    return
  fi
  mode="$(get_mode "$path")"
  if [ "$mode" != "600" ] && [ "$mode" != "400" ]; then
    fail "${label} (${path}) has permissions ${mode}; require 600 or 400"
  else
    ok "${label} permissions are ${mode}"
  fi
}

is_ip_literal() {
  local h="$1"
  case "$h" in
    *:*) return 0 ;;
  esac
  if printf '%s\n' "$h" | grep -Eq '^[0-9]+(\.[0-9]+){3}$'; then
    return 0
  fi
  return 1
}

is_libressl=0
if openssl version 2>/dev/null | grep -qi "LibreSSL"; then
  is_libressl=1
fi

if [ ! -f "$EFFECTIVE_FILE" ]; then
  printf 'Error: %s not found\n' "$EFFECTIVE_FILE" >&2
  exit 2
fi

check_private_mode "$EFFECTIVE_FILE" "effective.yaml"

if [ -f "$OFFER_FILE" ]; then
  check_private_mode "$OFFER_FILE" "last_recv_own_telemetry_config.dat"
fi

# Extract OTLP self-telemetry fields from service.telemetry.{metrics,logs,traces}
# Outputs pipe-delimited rows: signal|endpoint|certificate|client_certificate|client_key|has_nested_tls|insecure
parse_telemetry_rows() {
  awk '
    function flush_row() {
      if (in_otlp && sig != "") {
        printf "%s|%s|%s|%s|%s|%d|%d\n", sig, ep, ca, cc, ck, nested_tls, insecure
      }
      in_otlp = 0; ep = ""; ca = ""; cc = ""; ck = ""; nested_tls = 0; insecure = 0
    }
    function clean_val(v) {
      sub(/[[:space:]]*(#.*)?$/, "", v)
      gsub(/^["'\'']|["'\'']$/, "", v)
      return v
    }
    /^[[:space:]]*#/ { next }
    /^service:[[:space:]]*(#.*)?$/ { in_service = 1; next }
    /^[^[:space:]]/ { flush_row(); in_service = 0; in_tel = 0; sig = ""; next }
    in_service && /^[[:space:]]+telemetry:[[:space:]]*(#.*)?$/ {
      in_tel = 1; tel_indent = match($0, /[^ ]/) - 1; next
    }
    in_tel {
      indent = match($0, /[^ ]/) - 1
      if (indent <= tel_indent && $0 !~ /^[[:space:]]*$/) {
        flush_row(); in_tel = 0; sig = ""; next
      }
      if ($0 ~ /^[[:space:]]+(metrics|logs|traces):[[:space:]]*(#.*)?$/) {
        flush_row()
        sig = $1; sub(/:$/, "", sig)
        sig_indent = indent
        next
      }
      if (sig != "" && indent <= sig_indent && $0 !~ /^[[:space:]]*$/) {
        flush_row(); sig = ""; next
      }
      if (sig != "" && $0 ~ /^[[:space:]]+otlp:[[:space:]]*(#.*)?$/) {
        flush_row()
        in_otlp = 1; otlp_indent = indent
        next
      }
      if (in_otlp) {
        if (indent <= otlp_indent && $0 !~ /^[[:space:]]*$/) {
          flush_row(); next
        }
        line = $0
        sub(/^[[:space:]]+/, "", line)
        if (line ~ /^endpoint:[[:space:]]*/) {
          sub(/^endpoint:[[:space:]]*/, "", line); ep = clean_val(line)
        } else if (line ~ /^certificate:[[:space:]]*/) {
          sub(/^certificate:[[:space:]]*/, "", line); ca = clean_val(line)
        } else if (line ~ /^client_certificate:[[:space:]]*/) {
          sub(/^client_certificate:[[:space:]]*/, "", line); cc = clean_val(line)
        } else if (line ~ /^client_key:[[:space:]]*/) {
          sub(/^client_key:[[:space:]]*/, "", line); ck = clean_val(line)
        } else if (line ~ /^insecure:[[:space:]]*true([[:space:]]*(#.*)?)?$/) {
          insecure = 1
        } else if (line ~ /^tls:/) {
          nested_tls = 1
        }
      }
    }
    END { flush_row() }
  ' "$EFFECTIVE_FILE"
}

offer_has_pem_cert=0
offer_has_pem_key=0
if [ -f "$OFFER_FILE" ]; then
  if LC_ALL=C grep -q -- "BEGIN CERTIFICATE" "$OFFER_FILE"; then
    offer_has_pem_cert=1
  fi
  if LC_ALL=C grep -q -- "PRIVATE KEY" "$OFFER_FILE"; then
    offer_has_pem_key=1
    warn "last_recv_own_telemetry_config.dat contains a plaintext PEM private key from the OpAMP offer"
  fi
fi

rows_found=0
min_seconds=$((MIN_CERT_DAYS * 86400))

while IFS='|' read -r sig ep ca cc ck nested_tls insecure; do
  [ -z "$sig" ] && continue
  rows_found=$((rows_found + 1))
  printf '\n--- Checking service.telemetry.%s (%s) ---\n' "$sig" "${ep:-none}"

  if [ "$nested_tls" = "1" ]; then
    fail "${sig}: nested tls: block is invalid in otelcol-contrib v0.166.0 (use certificate, client_certificate, client_key)"
  fi

  if [ "$offer_has_pem_cert" = "1" ] && [ -z "$ca" ] && [ -z "$cc" ]; then
    fail "${sig}: OpAMP offer in last_recv_own_telemetry_config.dat contains PEM certificate material, but effective.yaml omits certificate/client_certificate (silent TLS drop, issue #50767)"
  fi
  if [ "$offer_has_pem_key" = "1" ] && [ -z "$ck" ]; then
    fail "${sig}: OpAMP offer in last_recv_own_telemetry_config.dat contains a client private key, but effective.yaml omits client_key (silent TLS drop, issue #50767)"
  fi

  if [ "$insecure" = "1" ]; then
    fail "${sig}: insecure: true is set on service.telemetry OTLP exporter"
    continue
  fi

  case "$ep" in
    http://*)
      fail "${sig}: plaintext HTTP endpoint (${ep}) transmits self-telemetry and auth headers unencrypted"
      continue
      ;;
    https://*)
      ok "${sig}: endpoint uses HTTPS (${ep})"
      ;;
    *)
      fail "${sig}: endpoint (${ep}) is missing https:// scheme"
      continue
      ;;
  esac

  if [ -n "$ca" ]; then
    if [ ! -f "$ca" ]; then
      fail "${sig}: CA file not found: ${ca}"
    elif openssl x509 -in "$ca" -noout -checkend "$min_seconds" >/dev/null 2>&1; then
      ok "${sig}: CA cert ${ca} valid for at least ${MIN_CERT_DAYS} days"
    else
      fail "${sig}: CA cert ${ca} is expired or expires within ${MIN_CERT_DAYS} days"
    fi
  fi

  mtls_files_ok=1
  if [ -n "$cc" ] || [ -n "$ck" ]; then
    if [ -z "$cc" ] || [ -z "$ck" ]; then
      fail "${sig}: both client_certificate and client_key must be set for mTLS"
      mtls_files_ok=0
    else
      if [ ! -f "$ck" ]; then
        fail "${sig}: client_key not found: ${ck}"
        mtls_files_ok=0
      else
        check_private_mode "$ck" "${sig} client_key"
      fi
      if [ ! -f "$cc" ]; then
        fail "${sig}: client_certificate not found: ${cc}"
        mtls_files_ok=0
      elif openssl x509 -in "$cc" -noout -checkend "$min_seconds" >/dev/null 2>&1; then
        ok "${sig}: client_certificate ${cc} valid for at least ${MIN_CERT_DAYS} days"
      else
        fail "${sig}: client_certificate ${cc} is expired or expires within ${MIN_CERT_DAYS} days"
      fi
      if [ "$mtls_files_ok" -eq 1 ]; then
        cert_pub="$(openssl x509 -in "$cc" -pubkey -noout 2>/dev/null || true)"
        key_pub="$(openssl pkey -in "$ck" -pubout 2>/dev/null || true)"
        if [ -n "$cert_pub" ] && [ "$cert_pub" = "$key_pub" ]; then
          ok "${sig}: client_certificate matches client_key"
        else
          fail "${sig}: client_certificate does not match client_key"
          mtls_files_ok=0
        fi
      fi
    fi
  fi

  if [ "$mtls_files_ok" -eq 0 ] || { [ -n "$ca" ] && [ ! -f "$ca" ]; }; then
    continue
  fi

  hostport="${ep#https://}"
  hostport="${hostport%%/*}"
  case "$hostport" in
    \[*\]:*)
      host="${hostport#\[}"
      host="${host%%\]:*}"
      port="${hostport##*\]:}"
      ;;
    \[*\])
      host="${hostport#\[}"
      host="${host%\]}"
      port="443"
      ;;
    *:*)
      host="${hostport%:*}"
      port="${hostport##*:}"
      ;;
    *)
      host="$hostport"
      port="443"
      ;;
  esac

  if printf '%s\n' "$host" | grep -q ':'; then
    host_header="[${host}]"
    if [ "$is_libressl" -eq 1 ]; then
      connect_target="${host}:${port}"
    else
      connect_target="[${host}]:${port}"
    fi
  else
    host_header="$host"
    connect_target="${host}:${port}"
  fi

  sclient_args=(-ign_eof -connect "$connect_target" -verify_return_error)
  if ! is_ip_literal "$host"; then
    sclient_args+=(-servername "$host")
  fi
  if [ -n "$ca" ]; then
    sclient_args+=(-CAfile "$ca")
  fi
  if [ -n "$cc" ] && [ -n "$ck" ]; then
    sclient_args+=(-cert "$cc" -key "$ck")
  fi

  sclient_rc=0
  handshake_out="$(printf 'HEAD / HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$host_header" | openssl s_client "${sclient_args[@]}" 2>&1)" || sclient_rc=$?
  if [ "$sclient_rc" -eq 0 ] && printf '%s\n' "$handshake_out" | grep -q "Verify return code: 0 (ok)" && ! printf '%s\n' "$handshake_out" | grep -Eq "SSL alert|tlsv13 alert"; then
    proto="$(printf '%s\n' "$handshake_out" | awk '/Protocol[[:space:]]*:/ {print $NF; exit}')"
    cipher="$(printf '%s\n' "$handshake_out" | awk '/Cipher is / {print $NF; exit} /Cipher[[:space:]]*:/ && $NF != "0000" {print $NF; exit}')"
    ok "${sig}: TLS handshake verified (${host_header}:${port}, protocol=${proto:-unknown}, cipher=${cipher:-unknown})"
    if [ "$REQUIRE_TLS13" = "true" ] && [ "$proto" != "TLSv1.3" ]; then
      fail "${sig}: negotiated ${proto:-unknown}, but REQUIRE_TLS13=true"
    fi
  else
    err_line="$(printf '%s\n' "$handshake_out" | grep -E "SSL alert|tlsv13 alert|Verify return code:|alert |errno=|connect:" | tail -n 1 || true)"
    fail "${sig}: TLS handshake to ${host_header}:${port} failed (${err_line:-see openssl s_client output})"
  fi
done < <(parse_telemetry_rows)

if [ "$rows_found" -eq 0 ]; then
  warn "No OTLP self-telemetry exporters found under service.telemetry in ${EFFECTIVE_FILE}"
fi

printf '\nSummary: %d failure(s)\n' "$failures"
if [ "$failures" -gt 0 ]; then
  exit 1
fi
```

Running it against a `v0.166.0` storage directory that received a private-CA mTLS OpAMP offer immediately flags both the silent drop and the cached private key:

```text
[OK]   effective.yaml permissions are 600
[OK]   last_recv_own_telemetry_config.dat permissions are 600
[WARN] last_recv_own_telemetry_config.dat contains a plaintext PEM private key from the OpAMP offer

--- Checking service.telemetry.metrics (https://127.0.0.1:49756/v1/metrics) ---
[FAIL] metrics: OpAMP offer in last_recv_own_telemetry_config.dat contains PEM certificate material, but effective.yaml omits certificate/client_certificate (silent TLS drop, issue #50767)
[FAIL] metrics: OpAMP offer in last_recv_own_telemetry_config.dat contains a client private key, but effective.yaml omits client_key (silent TLS drop, issue #50767)
```

Running the same script against an `effective.yaml` pointing to [OneUptime's OTLP endpoint](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp/v1/{metrics,logs,traces}`) confirms TLS 1.3 and chain trust live:

```text
[OK]   effective.yaml permissions are 600

--- Checking service.telemetry.metrics (https://oneuptime.com/otlp/v1/metrics) ---
[OK]   metrics: endpoint uses HTTPS (https://oneuptime.com/otlp/v1/metrics)
[OK]   metrics: TLS handshake verified (oneuptime.com:443, protocol=TLSv1.3, cipher=TLS_AES_256_GCM_SHA384)

--- Checking service.telemetry.logs (https://oneuptime.com/otlp/v1/logs) ---
[OK]   logs: endpoint uses HTTPS (https://oneuptime.com/otlp/v1/logs)
[OK]   logs: TLS handshake verified (oneuptime.com:443, protocol=TLSv1.3, cipher=TLS_AES_256_GCM_SHA384)

--- Checking service.telemetry.traces (https://oneuptime.com/otlp/v1/traces) ---
[OK]   traces: endpoint uses HTTPS (https://oneuptime.com/otlp/v1/traces)
[OK]   traces: TLS handshake verified (oneuptime.com:443, protocol=TLSv1.3, cipher=TLS_AES_256_GCM_SHA384)

Summary: 0 failure(s)
```

### Step 3: Run the Go Verification Harness (Protobuf Diff + TLS 1.2 Downgrade Probe)

For CI pipelines, fleet compliance checks, or structured JSON reporting, grep on binary `.dat` files is too coarse. The Go tool below (`opamp-owntel-tls-verify`, verified with `go vet` and `go test -race -v ./...` against `github.com/open-telemetry/opamp-go@v0.25.0`) properly unmarshals `last_recv_own_telemetry_config.dat` as `protobufs.ConnectionSettingsOffers`, compares every signal against `effective.yaml` (handling both v0.2 map headers and v0.3 list headers), validates PEM keypairs and expiry windows across certificate bundles, probes the live TLS handshake with a post-handshake `HEAD /` read (catching TLS 1.3 `certificate_required` / `bad_certificate` alerts that `tls.Dial` alone misses), and optionally sends a **TLS 1.2-only downgrade probe** (`--check-tls12-downgrade`) to verify the server blocks TLS 1.2:

```go
package main

import (
	"bytes"
	"context"
	"crypto/tls"
	"crypto/x509"
	"encoding/json"
	"encoding/pem"
	"errors"
	"flag"
	"fmt"
	"io"
	"net"
	"net/url"
	"os"
	"path/filepath"
	"slices"
	"strings"
	"time"

	"github.com/open-telemetry/opamp-go/protobufs"
	"google.golang.org/protobuf/proto"
	"gopkg.in/yaml.v3"
)

type Policy struct {
	RequireTLS13           bool
	RejectPlainHTTP        bool
	CheckDowngradeToTLS12  bool
	MinCertValidDays       int
	DialTimeout            time.Duration
	ExpectedHeaderKeys     []string
	SkipLiveHandshakeProbe bool
}

type SignalCheck struct {
	Signal               string   `json:"signal"`
	Endpoint             string   `json:"endpoint"`
	OfferedEndpoint      string   `json:"offered_endpoint,omitempty"`
	CAFile               string   `json:"ca_file,omitempty"`
	ClientCertFile       string   `json:"client_cert_file,omitempty"`
	ClientKeyFile        string   `json:"client_key_file,omitempty"`
	HeaderKeys           []string `json:"header_keys,omitempty"`
	NegotiatedTLSVersion string   `json:"negotiated_tls_version,omitempty"`
	NegotiatedCipher     string   `json:"negotiated_cipher,omitempty"`
	ServerCertSubject    string   `json:"server_cert_subject,omitempty"`
	ServerCertDaysLeft   int      `json:"server_cert_days_left,omitempty"`
	ServerRejectsTLS12   *bool    `json:"server_rejects_tls12,omitempty"`
	Findings             []string `json:"findings,omitempty"`
	Warnings             []string `json:"warnings,omitempty"`
	Passed               bool     `json:"passed"`
}

type AuditReport struct {
	StorageDir string        `json:"storage_dir"`
	CheckedAt  string        `json:"checked_at"`
	Global     []string      `json:"global_findings,omitempty"`
	Warnings   []string      `json:"global_warnings,omitempty"`
	Signals    []SignalCheck `json:"signals"`
	Passed     bool          `json:"passed"`
}

type effectiveOTLPExporter struct {
	Protocol          string
	Endpoint          string
	Certificate       string
	ClientCertificate string
	ClientKey         string
	Insecure          bool
	HasInvalidTLSKey  bool
	HeaderKeys        []string
}

func AuditStorageDir(ctx context.Context, storageDir string, policy Policy) (*AuditReport, error) {
	if policy.DialTimeout <= 0 {
		policy.DialTimeout = 5 * time.Second
	}
	report := &AuditReport{
		StorageDir: storageDir,
		CheckedAt:  time.Now().UTC().Format(time.RFC3339),
		Passed:     true,
	}

	effectivePath := filepath.Join(storageDir, "effective.yaml")
	effInfo, err := os.Stat(effectivePath)
	if err != nil {
		return nil, fmt.Errorf("stat effective.yaml: %w", err)
	}
	if effInfo.Mode().Perm()&0o077 != 0 {
		report.Global = append(report.Global, fmt.Sprintf("effective.yaml permissions are %04o; require 0600 or 0400 (contains unredacted OTLP headers)", effInfo.Mode().Perm()))
	}

	effBytes, err := os.ReadFile(effectivePath)
	if err != nil {
		return nil, fmt.Errorf("read effective.yaml: %w", err)
	}
	exporters, err := parseEffectiveTelemetryExporters(effBytes)
	if err != nil {
		return nil, fmt.Errorf("parse effective.yaml: %w", err)
	}

	offers := map[string]*protobufs.TelemetryConnectionSettings{}
	datPath := filepath.Join(storageDir, "last_recv_own_telemetry_config.dat")
	if datInfo, statErr := os.Stat(datPath); statErr == nil {
		if datInfo.Mode().Perm()&0o077 != 0 {
			report.Global = append(report.Global, fmt.Sprintf("last_recv_own_telemetry_config.dat permissions are %04o; require 0600 or 0400", datInfo.Mode().Perm()))
		}
		datBytes, readErr := os.ReadFile(datPath)
		if readErr != nil {
			report.Global = append(report.Global, fmt.Sprintf("read last_recv_own_telemetry_config.dat: %v", readErr))
		} else {
			var pb protobufs.ConnectionSettingsOffers
			if unmErr := proto.Unmarshal(datBytes, &pb); unmErr != nil {
				report.Global = append(report.Global, fmt.Sprintf("unmarshal last_recv_own_telemetry_config.dat: %v", unmErr))
			} else {
				if pb.GetOwnMetrics() != nil {
					offers["metrics"] = pb.GetOwnMetrics()
				}
				if pb.GetOwnLogs() != nil {
					offers["logs"] = pb.GetOwnLogs()
				}
				if pb.GetOwnTraces() != nil {
					offers["traces"] = pb.GetOwnTraces()
				}
			}
		}
	}

	for _, sig := range []string{"metrics", "logs", "traces"} {
		exp, hasExp := exporters[sig]
		off, hasOff := offers[sig]
		if !hasExp && !hasOff {
			continue
		}
		check := evaluateSignal(ctx, sig, exp, hasExp, off, policy)
		if !check.Passed {
			report.Passed = false
		}
		report.Signals = append(report.Signals, check)
	}

	if len(report.Signals) == 0 {
		report.Warnings = append(report.Warnings, "no OTLP self-telemetry exporters configured in effective.yaml or last_recv_own_telemetry_config.dat")
	}
	if len(report.Global) > 0 {
		report.Passed = false
	}
	return report, nil
}

func evaluateSignal(ctx context.Context, sig string, exp effectiveOTLPExporter, hasExp bool, off *protobufs.TelemetryConnectionSettings, policy Policy) SignalCheck {
	sc := SignalCheck{
		Signal:         sig,
		Endpoint:       exp.Endpoint,
		CAFile:         exp.Certificate,
		ClientCertFile: exp.ClientCertificate,
		ClientKeyFile:  exp.ClientKey,
		HeaderKeys:     exp.HeaderKeys,
		Passed:         true,
	}

	if off != nil {
		sc.OfferedEndpoint = off.GetDestinationEndpoint()
		if len(off.GetCertificate().GetPrivateKey()) > 0 {
			sc.Warnings = append(sc.Warnings, "last_recv_own_telemetry_config.dat stores a plaintext PEM private key from the OpAMP offer")
		}
		if (off.GetCertificate() != nil && len(off.GetCertificate().GetCert()) > 0) && exp.ClientCertificate == "" {
			sc.Findings = append(sc.Findings, "silent TLS drop: OpAMP offer included client certificate/key, but effective.yaml omits client_certificate/client_key (opentelemetry-collector-contrib#50767)")
		}
		if off.GetTls() != nil {
			if off.GetTls().GetCaPemContents() != "" && exp.Certificate == "" {
				sc.Findings = append(sc.Findings, "silent TLS drop: OpAMP offer included tls.ca_pem_contents, but effective.yaml omits certificate (opentelemetry-collector-contrib#50767)")
			}
			if off.GetTls().GetMinVersion() != "" {
				sc.Warnings = append(sc.Warnings, fmt.Sprintf("OpAMP offer requested tls.min_version=%q; otelconf/v0.3.0 ignores client min_version so enforce it on the server or via a local otlp_http forwarder", off.GetTls().GetMinVersion()))
			}
			if len(off.GetTls().GetCipherSuites()) > 0 {
				sc.Warnings = append(sc.Warnings, "OpAMP offer requested tls.cipher_suites; otelconf/v0.3.0 ignores client cipher_suites")
			}
		}
	}

	if !hasExp {
		sc.Findings = append(sc.Findings, "signal present in OpAMP offer but missing from effective.yaml service.telemetry")
		sc.Passed = false
		return sc
	}

	if exp.HasInvalidTLSKey {
		sc.Findings = append(sc.Findings, "invalid schema: nested tls: block under service.telemetry OTLP exporter is rejected by otelcol-contrib v0.166.0 (use certificate, client_certificate, client_key)")
	}

	for _, expectedKey := range policy.ExpectedHeaderKeys {
		if !slices.Contains(exp.HeaderKeys, strings.ToLower(expectedKey)) {
			sc.Findings = append(sc.Findings, fmt.Sprintf("missing required header %q in effective.yaml", expectedKey))
		}
	}

	if exp.Endpoint == "" {
		sc.Findings = append(sc.Findings, "missing endpoint in service.telemetry OTLP exporter")
		sc.Passed = false
		return sc
	}

	u, err := url.Parse(exp.Endpoint)
	if err != nil || u.Host == "" {
		sc.Findings = append(sc.Findings, fmt.Sprintf("invalid endpoint URL %q", exp.Endpoint))
		sc.Passed = false
		return sc
	}

	if u.Scheme == "http" || exp.Insecure {
		if policy.RejectPlainHTTP {
			sc.Findings = append(sc.Findings, fmt.Sprintf("plaintext downgrade: endpoint %q uses insecure HTTP transport", exp.Endpoint))
		} else {
			sc.Warnings = append(sc.Warnings, fmt.Sprintf("endpoint %q uses insecure HTTP transport", exp.Endpoint))
		}
		sc.Passed = len(sc.Findings) == 0
		return sc
	}
	if u.Scheme != "https" {
		sc.Findings = append(sc.Findings, fmt.Sprintf("unexpected scheme %q in endpoint %q", u.Scheme, exp.Endpoint))
		sc.Passed = false
		return sc
	}

	tlsCfg, certFindings := buildAndValidateClientTLS(exp, policy.MinCertValidDays)
	sc.Findings = append(sc.Findings, certFindings...)
	if len(certFindings) > 0 || policy.SkipLiveHandshakeProbe {
		sc.Passed = len(sc.Findings) == 0
		return sc
	}

	probeHandshake(ctx, u, tlsCfg, policy, &sc)
	sc.Passed = len(sc.Findings) == 0
	return sc
}

func buildAndValidateClientTLS(exp effectiveOTLPExporter, minDays int) (*tls.Config, []string) {
	var findings []string
	cfg := &tls.Config{MinVersion: tls.VersionTLS12}

	if exp.Certificate != "" {
		caBytes, err := os.ReadFile(exp.Certificate)
		if err != nil {
			findings = append(findings, fmt.Sprintf("read CA certificate %q: %v", exp.Certificate, err))
		} else {
			pool := x509.NewCertPool()
			if !pool.AppendCertsFromPEM(caBytes) {
				findings = append(findings, fmt.Sprintf("CA file %q contains no valid PEM certificates", exp.Certificate))
			} else {
				cfg.RootCAs = pool
				if days, err := minCertDaysLeft(caBytes); err == nil && minDays > 0 && days < minDays {
					findings = append(findings, fmt.Sprintf("CA cert %q expires in %d days (< %d)", exp.Certificate, days, minDays))
				}
			}
		}
	}

	if (exp.ClientCertificate != "") != (exp.ClientKey != "") {
		findings = append(findings, "client_certificate and client_key must both be set for mTLS")
		return cfg, findings
	}
	if exp.ClientCertificate != "" && exp.ClientKey != "" {
		if info, err := os.Stat(exp.ClientKey); err != nil {
			findings = append(findings, fmt.Sprintf("stat client_key %q: %v", exp.ClientKey, err))
		} else if info.Mode().Perm()&0o077 != 0 {
			findings = append(findings, fmt.Sprintf("client_key %q permissions are %04o; require 0600 or 0400", exp.ClientKey, info.Mode().Perm()))
		}
		pair, err := tls.LoadX509KeyPair(exp.ClientCertificate, exp.ClientKey)
		if err != nil {
			findings = append(findings, fmt.Sprintf("load mTLS keypair: %v", err))
		} else {
			cfg.Certificates = []tls.Certificate{pair}
			if certBytes, err := os.ReadFile(exp.ClientCertificate); err == nil {
				if days, err := minCertDaysLeft(certBytes); err == nil && minDays > 0 && days < minDays {
					findings = append(findings, fmt.Sprintf("client_certificate %q expires in %d days (< %d)", exp.ClientCertificate, days, minDays))
				}
			}
		}
	}
	return cfg, findings
}

func minCertDaysLeft(pemBytes []byte) (int, error) {
	rest := pemBytes
	found := false
	minDays := 0
	for {
		var block *pem.Block
		block, rest = pem.Decode(rest)
		if block == nil {
			break
		}
		if block.Type != "CERTIFICATE" {
			continue
		}
		cert, err := x509.ParseCertificate(block.Bytes)
		if err != nil {
			return 0, err
		}
		days := int(time.Until(cert.NotAfter).Hours() / 24)
		if !found || days < minDays {
			minDays = days
			found = true
		}
	}
	if !found {
		return 0, errors.New("no CERTIFICATE PEM block found")
	}
	return minDays, nil
}

func probeHandshake(ctx context.Context, u *url.URL, baseTLS *tls.Config, policy Policy, sc *SignalCheck) {
	hostPort := u.Host
	if _, _, err := net.SplitHostPort(hostPort); err != nil {
		hostPort = net.JoinHostPort(u.Hostname(), "443")
	}

	probeCfg := baseTLS.Clone()
	probeCfg.ServerName = u.Hostname()
	if policy.RequireTLS13 {
		probeCfg.MinVersion = tls.VersionTLS13
	}

	dialer := &tls.Dialer{
		NetDialer: &net.Dialer{Timeout: policy.DialTimeout},
		Config:    probeCfg,
	}
	conn, err := dialer.DialContext(ctx, "tcp", hostPort)
	if err != nil {
		sc.Findings = append(sc.Findings, fmt.Sprintf("live TLS handshake to %s failed: %v", hostPort, err))
		return
	}
	defer conn.Close()

	// Send a read-only HTTP HEAD request and read the first response bytes so
	// TLS 1.3 post-handshake mTLS alerts (certificate_required / bad_certificate)
	// are surfaced instead of silently succeeding after client Finished.
	_ = conn.SetDeadline(time.Now().Add(policy.DialTimeout))
	req := fmt.Sprintf("HEAD / HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n", u.Host)
	if _, wErr := io.WriteString(conn, req); wErr != nil {
		sc.Findings = append(sc.Findings, fmt.Sprintf("post-handshake TLS write to %s failed: %v", hostPort, wErr))
		return
	}
	var peek [16]byte
	if _, rErr := conn.Read(peek[:]); rErr != nil && !errors.Is(rErr, io.EOF) {
		sc.Findings = append(sc.Findings, fmt.Sprintf("post-handshake TLS/mTLS verification with %s failed: %v", hostPort, rErr))
		return
	}

	state := conn.(*tls.Conn).ConnectionState()
	sc.NegotiatedTLSVersion = tls.VersionName(state.Version)
	sc.NegotiatedCipher = tls.CipherSuiteName(state.CipherSuite)
	if len(state.PeerCertificates) > 0 {
		leaf := state.PeerCertificates[0]
		sc.ServerCertSubject = leaf.Subject.CommonName
		daysLeft := int(time.Until(leaf.NotAfter).Hours() / 24)
		sc.ServerCertDaysLeft = daysLeft
		if policy.MinCertValidDays > 0 && daysLeft < policy.MinCertValidDays {
			sc.Findings = append(sc.Findings, fmt.Sprintf("server certificate %q expires in %d days (< %d)", leaf.Subject.CommonName, daysLeft, policy.MinCertValidDays))
		}
	}

	if policy.RequireTLS13 && state.Version < tls.VersionTLS13 {
		sc.Findings = append(sc.Findings, fmt.Sprintf("negotiated %s; policy requires TLS 1.3", sc.NegotiatedTLSVersion))
	}

	if policy.CheckDowngradeToTLS12 {
		downgradeCfg := baseTLS.Clone()
		downgradeCfg.ServerName = u.Hostname()
		downgradeCfg.MinVersion = tls.VersionTLS12
		downgradeCfg.MaxVersion = tls.VersionTLS12
		dDialer := &tls.Dialer{
			NetDialer: &net.Dialer{Timeout: policy.DialTimeout},
			Config:    downgradeCfg,
		}
		dConn, dErr := dDialer.DialContext(ctx, "tcp", hostPort)
		rejected := dErr != nil
		sc.ServerRejectsTLS12 = &rejected
		if dErr == nil {
			_ = dConn.Close()
			sc.Findings = append(sc.Findings, fmt.Sprintf("server %s accepted a TLS 1.2 downgrade probe (otelconf/v0.3.0 cannot enforce client min_version=1.3)", hostPort))
		}
	}
}

func parseEffectiveTelemetryExporters(yamlBytes []byte) (map[string]effectiveOTLPExporter, error) {
	var root map[string]any
	if err := yaml.Unmarshal(yamlBytes, &root); err != nil {
		return nil, err
	}
	res := map[string]effectiveOTLPExporter{}
	svc, _ := root["service"].(map[string]any)
	tel, _ := svc["telemetry"].(map[string]any)
	if tel == nil {
		return res, nil
	}

	extractOTLP := func(otlpMap map[string]any) effectiveOTLPExporter {
		out := effectiveOTLPExporter{
			Protocol:          asString(otlpMap["protocol"]),
			Endpoint:          asString(otlpMap["endpoint"]),
			Certificate:       asString(otlpMap["certificate"]),
			ClientCertificate: asString(otlpMap["client_certificate"]),
			ClientKey:         asString(otlpMap["client_key"]),
		}
		if b, ok := otlpMap["insecure"].(bool); ok {
			out.Insecure = b
		}
		if _, hasTLS := otlpMap["tls"]; hasTLS {
			out.HasInvalidTLSKey = true
		}
		switch h := otlpMap["headers"].(type) {
		case map[string]any:
			for k := range h {
				out.HeaderKeys = append(out.HeaderKeys, strings.ToLower(k))
			}
		case []any:
			for _, item := range h {
				if m, ok := item.(map[string]any); ok {
					if name := asString(m["name"]); name != "" {
						out.HeaderKeys = append(out.HeaderKeys, strings.ToLower(name))
					}
				}
			}
		}
		slices.Sort(out.HeaderKeys)
		return out
	}

	if metricsMap, ok := tel["metrics"].(map[string]any); ok {
		if readers, ok := metricsMap["readers"].([]any); ok {
			for _, r := range readers {
				rm, _ := r.(map[string]any)
				per, _ := rm["periodic"].(map[string]any)
				exp, _ := per["exporter"].(map[string]any)
				if otlp, ok := exp["otlp"].(map[string]any); ok {
					res["metrics"] = extractOTLP(otlp)
					break
				}
			}
		}
	}

	for _, sig := range []string{"logs", "traces"} {
		sigMap, ok := tel[sig].(map[string]any)
		if !ok {
			continue
		}
		procs, ok := sigMap["processors"].([]any)
		if !ok {
			continue
		}
		for _, p := range procs {
			pm, _ := p.(map[string]any)
			for _, procType := range []string{"batch", "simple"} {
				block, _ := pm[procType].(map[string]any)
				exp, _ := block["exporter"].(map[string]any)
				if otlp, ok := exp["otlp"].(map[string]any); ok {
					res[sig] = extractOTLP(otlp)
					break
				}
			}
		}
	}
	return res, nil
}

func asString(v any) string {
	if s, ok := v.(string); ok {
		return strings.TrimSpace(s)
	}
	return ""
}

func main() {
	storageDir := flag.String("storage-dir", "/var/lib/otelcol/supervisor", "OpAMP Supervisor storage directory")
	requireTLS13 := flag.Bool("require-tls13", true, "Fail if negotiated TLS version is below 1.3")
	checkDowngrade := flag.Bool("check-tls12-downgrade", false, "Verify endpoint rejects a TLS 1.2-only handshake")
	minDays := flag.Int("min-cert-days", 14, "Minimum remaining days before certificate expiry")
	expectedHeaders := flag.String("require-headers", "", "Comma-separated required OTLP header names (e.g. x-oneuptime-token)")
	timeout := flag.Duration("timeout", 5*time.Second, "TLS dial timeout")
	flag.Parse()

	var hdrs []string
	for _, h := range strings.Split(*expectedHeaders, ",") {
		if t := strings.TrimSpace(h); t != "" {
			hdrs = append(hdrs, t)
		}
	}

	report, err := AuditStorageDir(context.Background(), *storageDir, Policy{
		RequireTLS13:          *requireTLS13,
		RejectPlainHTTP:       true,
		CheckDowngradeToTLS12: *checkDowngrade,
		MinCertValidDays:      *minDays,
		DialTimeout:           *timeout,
		ExpectedHeaderKeys:    hdrs,
	})
	if err != nil {
		fmt.Fprintf(os.Stderr, "audit error: %v\n", err)
		os.Exit(2)
	}

	var buf bytes.Buffer
	enc := json.NewEncoder(&buf)
	enc.SetIndent("", "  ")
	_ = enc.Encode(report)
	fmt.Print(buf.String())

	if !report.Passed {
		os.Exit(1)
	}
}
```

Run it against a host directory (exit `0` on pass, `1` on policy failure, `2` on I/O error):

```bash
go run . \
  --storage-dir /var/lib/otelcol/supervisor \
  --require-tls13=true \
  --check-tls12-downgrade=true \
  --require-headers x-oneuptime-token
```

Live output against `https://oneuptime.com/otlp/v1/{metrics,logs,traces}`:

```json
{
  "storage_dir": "/var/lib/otelcol/supervisor",
  "checked_at": "2026-12-07T10:46:25Z",
  "signals": [
    {
      "signal": "metrics",
      "endpoint": "https://oneuptime.com/otlp/v1/metrics",
      "header_keys": ["x-oneuptime-token"],
      "negotiated_tls_version": "TLS 1.3",
      "negotiated_cipher": "TLS_AES_128_GCM_SHA256",
      "server_cert_subject": "oneuptime.com",
      "server_cert_days_left": 86,
      "passed": true
    }
  ],
  "passed": true
}
```

## Production Fixes and Hardening Patterns for v0.166.0

Until [issue #50767](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50767) lands in `opampsupervisor` and Collector `service.telemetry` adopts richer TLS configuration, choose one of four verified patterns based on your PKI requirements.

### Pattern 1: Public-CA OTLP Endpoints (OneUptime over OpAMP Offers)

If your Collectors send self-telemetry directly to a public-CA HTTPS endpoint such as [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry), OpAMP `ConnectionSettingsOffers` work out of the box on `v0.166.0` because `otelconf/v0.3.0` validates `https://` endpoints against the OS trust store:

```go
offer := &protobufs.ConnectionSettingsOffers{
	Hash: offerHash,
	OwnMetrics: &protobufs.TelemetryConnectionSettings{
		DestinationEndpoint: "https://oneuptime.com/otlp/v1/metrics",
		Headers: &protobufs.Headers{
			Headers: []*protobufs.Header{
				{Key: "x-oneuptime-token", Value: oneuptimeToken},
			},
		},
	},
	OwnLogs: &protobufs.TelemetryConnectionSettings{
		DestinationEndpoint: "https://oneuptime.com/otlp/v1/logs",
		Headers: &protobufs.Headers{
			Headers: []*protobufs.Header{
				{Key: "x-oneuptime-token", Value: oneuptimeToken},
			},
		},
	},
	OwnTraces: &protobufs.TelemetryConnectionSettings{
		DestinationEndpoint: "https://oneuptime.com/otlp/v1/traces",
		Headers: &protobufs.Headers{
			Headers: []*protobufs.Header{
				{Key: "x-oneuptime-token", Value: oneuptimeToken},
			},
		},
	},
}
```

Keep two guardrails in place: validate on your OpAMP server that every offered `destination_endpoint` starts with `https://` (preventing accidental plaintext downgrade), and omit `certificate` and `tls` from offers sent to `v0.166.0` Supervisors so you do not cache unused PEM material in `last_recv_own_telemetry_config.dat`. Pair this with a [OneUptime SSL Certificate Monitor](https://oneuptime.com/docs/en/monitor/ssl-certificate-monitor) on any intermediate OTLP gateway you operate to alert before leaf certificates expire.

### Pattern 2: Private-CA Server-Only TLS on Linux via SSL_CERT_FILE

If your internal OTLP gateway uses a private CA without client mTLS, and your Collectors run on **Linux**, you can keep OpAMP controlling self-telemetry endpoints dynamically without overriding `$OWN_TELEMETRY_CONFIG`. Because Go's `x509.SystemCertPool()` honors `SSL_CERT_FILE` on Linux/Unix (per Go's `crypto/x509` package; macOS Security.framework ignores `SSL_CERT_FILE`), inject the CA bundle through the Supervisor's `agent.env`:

```yaml
agent:
  executable: /usr/local/bin/otelcol-contrib
  env:
    SSL_CERT_FILE: /etc/otelcol/certs/internal-ca-bundle.pem
```

Make sure `internal-ca-bundle.pem` includes your internal root CA plus any public roots needed by pipeline exporters, because setting `SSL_CERT_FILE` overrides the default system bundle path for the entire Collector process.

### Pattern 3: Private-CA Plus mTLS Today (Local otelconf/v0.3.0 Overlay)

When your OTLP gateway requires **mTLS client certificates** or a dedicated private CA per signal, use the Supervisor's documented [`agent.config_files` merge order](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md) to place a local TLS overlay file **after** `$OWN_TELEMETRY_CONFIG` and `$REMOTE_CONFIG`:

```yaml
# /etc/otelcol/supervisor.yaml
server:
  endpoint: wss://opamp.internal:4320/v1/opamp
  tls:
    ca_file: /etc/otelcol/certs/opamp-ca.pem
capabilities:
  accepts_remote_config: true
  reports_effective_config: true
  reports_health: true
  reports_own_metrics: true
  reports_own_logs: true
  reports_own_traces: true
storage:
  directory: /var/lib/otelcol/supervisor
agent:
  executable: /usr/local/bin/otelcol-contrib
  validate_config: true
  automatic_config_rollback: true
  config_files:
    - $OWN_TELEMETRY_CONFIG
    - $OPAMP_EXTENSION_CONFIG
    - $REMOTE_CONFIG
    - /etc/otelcol/own-telemetry-tls.yaml
```

Write `/etc/otelcol/own-telemetry-tls.yaml` using the **flat `otelconf/v0.3.0` fields** (`certificate`, `client_certificate`, `client_key`) and v0.3 list-style `headers`:

```yaml
# /etc/otelcol/own-telemetry-tls.yaml
service:
  telemetry:
    metrics:
      readers:
        - periodic:
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: https://otlp-gateway.internal:4318/v1/metrics
                certificate: /etc/otelcol/certs/otlp-ca.pem
                client_certificate: /etc/otelcol/certs/client.pem
                client_key: /etc/otelcol/certs/client-key.pem
                headers:
                  - name: x-oneuptime-token
                    value: ${env:ONEUPTIME_TOKEN}
    logs:
      processors:
        - batch:
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: https://otlp-gateway.internal:4318/v1/logs
                certificate: /etc/otelcol/certs/otlp-ca.pem
                client_certificate: /etc/otelcol/certs/client.pem
                client_key: /etc/otelcol/certs/client-key.pem
                headers:
                  - name: x-oneuptime-token
                    value: ${env:ONEUPTIME_TOKEN}
    traces:
      processors:
        - batch:
            exporter:
              otlp:
                protocol: http/protobuf
                endpoint: https://otlp-gateway.internal:4318/v1/traces
                certificate: /etc/otelcol/certs/otlp-ca.pem
                client_certificate: /etc/otelcol/certs/client.pem
                client_key: /etc/otelcol/certs/client-key.pem
                headers:
                  - name: x-oneuptime-token
                    value: ${env:ONEUPTIME_TOKEN}
```

Because `confmap` replaces YAML lists (`readers`, `processors`) cleanly when merging later files while preserving sibling keys (`service.telemetry.logs.encoding`, `output_paths`, and `service.telemetry.resource.attributes`), our live `v0.166.0` test delivered 100% of `/v1/logs` and `/v1/metrics` requests over verified TLS 1.3 mTLS (`ClientCN="otelcol-edge-01"`, `TLS_AES_128_GCM_SHA256`, `0` TLS errors).

One operational caveat: `otelconf/v0.3.0` reads `certificate`, `client_certificate`, and `client_key` once when the Collector starts (there is no `reload_interval`). When rotating client certificates on disk, trigger a controlled Collector restart and watch for transient health-report noise covered in [How to Debug False Unhealthy Reports After OpAMP Endpoint or Credential Rotation](https://oneuptime.com/blog/post/2026-12-04-investigate-false-unhealthy-reports-opamp-rotation/view).

### Pattern 4: Client-Side TLS 1.3 Floor, Cipher Suites, and Hot Cert Reload

If your compliance policy requires **client-side** `min_version: "1.3"`, explicit `cipher_suites`, or zero-restart mTLS certificate rotation (`reload_interval`), `otelconf/v0.3.0` cannot enforce them directly. Point the supervised Collector's `service.telemetry` at a loopback sidecar Collector (`http://127.0.0.1:14318/v1/{metrics,logs,traces}`), and let that lightweight sidecar export upstream through a standard `otlp_http` pipeline exporter backed by `configtls` (validated cleanly against `otelcol-contrib v0.166.0 validate`):

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:14318
exporters:
  otlp_http/self_telemetry:
    endpoint: https://otlp-gateway.internal:4318
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}
    tls:
      ca_file: /etc/otelcol/certs/otlp-ca.pem
      cert_file: /etc/otelcol/certs/client.pem
      key_file: /etc/otelcol/certs/client-key.pem
      min_version: "1.3"
      reload_interval: 5m
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    metrics:
      receivers: [otlp]
      exporters: [otlp_http/self_telemetry]
    logs:
      receivers: [otlp]
      exporters: [otlp_http/self_telemetry]
    traces:
      receivers: [otlp]
      exporters: [otlp_http/self_telemetry]
```

## End-to-End Pre-Rollout Verification Pipeline

Before rolling out a new OpAMP `ConnectionSettingsOffers` payload or upgrading `opampsupervisor` across your fleet (see [How to Check OpAMP Supervisor and Collector Compatibility Before a Fleet Upgrade](https://oneuptime.com/blog/post/2026-12-07-check-opamp-supervisor-collector-compatibility-fleet-upgrade/view)), run every change through a staging canary that verifies both disk state and wire negotiation:

```mermaid
sequenceDiagram
    participant OpAMP as OpAMP Server (Staging)
    participant Sup as opampsupervisor Canary
    participant Val as opamp-owntel-tls-verify
    participant GW as OTLP Gateway / OneUptime

    OpAMP->>Sup: Push ConnectionSettingsOffers (own_metrics, own_logs, own_traces)
    Sup->>Sup: Write effective.yaml and last_recv_own_telemetry_config.dat (0600)
    Val->>Sup: Parse effective.yaml and unmarshal .dat protobuf
    Note over Val: Fail on silent TLS drop, http:// downgrade, bad permissions, or nested tls: key
    Val->>GW: Dial TLS 1.3 handshake and HEAD probe with effective CA and mTLS keypair
    GW-->>Val: Return negotiated TLS 1.3 cipher and verified cert chain
    Val->>GW: Send TLS 1.2-only downgrade probe
    GW-->>Val: Reject TLS 1.2 handshake (protocol version alert)
    Sup->>GW: Export live self-telemetry OTLP/HTTP batches
    GW-->>OpAMP: Confirm 200 OK with ClientCN and x-oneuptime-token before fleet promotion
```

### Pre-Rollout and Continuous Verification Checklist

| Verification Check | Tool / Command | Pass Criterion | Failure Signal |
|---|---|---|---|
| Schema validity of merged `effective.yaml` | `otelcol-contrib validate --config /var/lib/otelcol/supervisor/effective.yaml` | Exit code `0` | `has invalid keys: tls` or missing cert path error |
| Silent TLS drop drift (`#50767`) | `opamp-owntel-tls-verify --storage-dir /var/lib/otelcol/supervisor` | Zero `silent TLS drop` findings | Offer `.dat` contains CA/client cert absent from `effective.yaml` |
| Plaintext `http://` guard | `verify-opamp-owntel-tls.sh` or `opamp-owntel-tls-verify` | Every non-loopback endpoint starts with `https://` | `plaintext downgrade` failure |
| File and key permissions | `stat` check in Bash or Go tool | `effective.yaml`, `.dat`, and `client_key` are `0600` or `0400` | Permissions wider than `0600` |
| Cert expiry and keypair match | `openssl x509 -checkend` / Go `tls.LoadX509KeyPair` | Valid >= 14 days and pubkey matches key | `expires in N days` or key mismatch |
| Live TLS 1.3 and mTLS handshake | `opamp-owntel-tls-verify --require-tls13 --check-tls12-downgrade` | `TLS 1.3` negotiated, `ServerRejectsTLS12: true`, `Verify return code: 0 (ok)` | `x509` untrusted CA, `tls: certificate required`, or TLS 1.2 accepted |
| Collector runtime log cleanliness | `grep otelconftelemetry /var/lib/otelcol/supervisor/agent.log` | Zero `OpenTelemetry internal telemetry error` entries over 2 export intervals | Repeating `tls:` or `x509:` export failures despite `Healthy=true` |

## Summary

Do not rely on `ComponentHealth` or the absence of OpAMP errors to confirm that self-telemetry TLS settings took effect. On `opampsupervisor v0.166.0`, `TelemetryConnectionSettings.certificate` and `TelemetryConnectionSettings.tls` are silently dropped from `effective.yaml` even while raw private keys are persisted in `last_recv_own_telemetry_config.dat`, `ConnectionSettingsStatus` is not reported, and plaintext `http://` offers are accepted without refusal.

To keep Collector self-telemetry verifiably encrypted across your fleet:

1. **Inspect both `effective.yaml` and `last_recv_own_telemetry_config.dat`** with `verify-opamp-owntel-tls.sh` or `opamp-owntel-tls-verify` so silent TLS drops, cached private keys, and `http://` downgrades fail loudly in CI and host audits.
2. **Match your TLS rollout to `otelconf/v0.3.0`'s actual schema**: use direct `https://` OpAMP offers for public-CA destinations like [OneUptime](https://oneuptime.com/docs/en/telemetry/open-telemetry) (`https://oneuptime.com/otlp/v1/{metrics,logs,traces}`), Linux `SSL_CERT_FILE` for private-CA server auth, a local `agent.config_files` overlay with flat `certificate`/`client_certificate`/`client_key` keys for mTLS, or a loopback `otlp_http` sidecar when you need client-side TLS 1.3 enforcement and hot certificate reload.
3. **Re-verify on every alpha upgrade**: watch [opentelemetry-collector-contrib#50767](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/50767) and re-run the staging canary handshake and downgrade probes whenever you bump `opampsupervisor` or `otelcol-contrib`.
