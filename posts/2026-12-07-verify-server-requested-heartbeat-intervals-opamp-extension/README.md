# Verify Server-Requested Heartbeat Intervals in the OTel OpAMP Extension

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Observability, Go, SRE

Description: Learn how to verify whether the OpenTelemetry Collector opamp extension honors server-requested heartbeat_interval_seconds over WebSocket and HTTP transports.

You run thousands of OpenTelemetry Collectors connected to an OpAMP control plane through the Collector's `opamp` extension (`extension/opampextension`). To cut control-plane traffic from idle agents, your OpAMP server sends `ConnectionSettingsOffers.opamp.heartbeat_interval_seconds: 120` - or drops it to `5` seconds during an active rollout for faster liveness checks.

Then you check the wire and get conflicting signals:

- Older Collectors still send heartbeats every 30 seconds even though your server sent a new interval.
- Newer Collectors (`v0.164.0+`) never return a `ConnectionSettingsStatus` acknowledgement after receiving the offer.
- Turning on debug logs on the Collector prints `"Ignoring Opamp, agent does not have AcceptsOpAMPConnectionSettings capability"` right when your offer arrives - even when the heartbeat interval **did** change.

That mismatch comes from how `extension/opampextension` (tracked in [opentelemetry-collector-contrib#51427](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51427) and shipped via [PR #51426](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51426)) interacts with `opamp-go` across WebSocket and plain HTTP transports. Because `opampextension` does not report `ConnectionSettingsStatus`, checking logs or server acknowledgements will mislead you. The only reliable proof is inspecting the advertised `AgentCapabilities` bitmask and measuring actual inter-arrival deltas between consecutive `AgentToServer` messages on the wire.

This guide explains the exact mechanics inside `opentelemetry-collector-contrib v0.166.0` and `opamp-go v0.25.0`, highlights four silent traps that break interval changes across fleets, and provides a standalone Go verification harness you can run locally or in CI against both WebSocket and HTTP Collectors.

---

## Why Heartbeat Verification Is Deceptive Under the Hood

Three implementation details explain why a fleet can look healthy while ignoring your server's heartbeat policy - or look broken in debug logs while working fine.

### 1. `ReportsHeartbeat` Was Missing Before `v0.164.0`, Yet Heartbeats Still Fired Every 30s

The [OpAMP specification](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md) defines `AgentCapabilities.ReportsHeartbeat` (`0x00002000` / `8192`) to signal that an agent supports periodic heartbeats and will honor `OpAMPConnectionSettings.heartbeat_interval_seconds` offered by the server.

Prior to `opentelemetry-collector-contrib v0.164.0`, `extension/opampextension` did not expose or set `ReportsHeartbeat`. Yet inside `opamp-go`, both senders initialize a hardcoded 30-second timer unconditionally:

- `WSSender` ([wssender.go](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/wssender.go)) sets `defaultHeartbeatIntervalMs = 30 * 1000` and fires a heartbeat every time `heartbeatTimer` expires without checking the `ReportsHeartbeat` capability bit.
- `HTTPSender` ([httpsender.go](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/httpsender.go)) sets `defaultPollingIntervalMs = 30 * 1000` (overridden locally by `server.http.polling_interval`) and forces a status update whenever `pollingTimer` expires.

As a result, Collectors running `v0.163.0` or earlier - or Collectors on `v0.164.0+` with `capabilities.reports_heartbeat: false` - still appear alive every 30 seconds, while silently ignoring every `heartbeat_interval_seconds` offer from the server.

Starting in `v0.164.0` (verified in [`extension/opampextension/config.go` at `v0.166.0`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go)), `capabilities.reports_heartbeat` exists and defaults to `true`. With all default capabilities enabled, the extension advertises bitmask `0x6805` (`26629`):

- `ReportsStatus`: `0x0001` (`1`)
- `ReportsEffectiveConfig`: `0x0004` (`4`)
- `ReportsHealth`: `0x0800` (`2048`)
- `ReportsHeartbeat`: `0x2000` (`8192`)
- `ReportsAvailableComponents`: `0x4000` (`16384`)

Without `ReportsHeartbeat`, that default bitmask drops to `0x4805` (`18437`).

### 2. `opamp-go` Applies the Heartbeat Interval, Then Logs That It Ignored `Opamp`

Look at `rcvOpampConnectionSettings()` inside [`opamp-go v0.25.0`'s `receivedprocessor.go`](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/receivedprocessor.go):

```go
func (r *receivedProcessor) rcvOpampConnectionSettings(ctx context.Context, settings *protobufs.ConnectionSettingsOffers) {
	if settings == nil || settings.Opamp == nil {
		return
	}

	if r.hasCapability(protobufs.AgentCapabilities_AgentCapabilities_ReportsHeartbeat) {
		interval := time.Duration(settings.Opamp.HeartbeatIntervalSeconds) * time.Second
		if err := r.sender.SetHeartbeatInterval(interval); err != nil {
			r.logger.Errorf(ctx, "Failed to set heartbeat interval: %v", err)
		}
	}

	if r.hasCapability(protobufs.AgentCapabilities_AgentCapabilities_AcceptsOpAMPConnectionSettings) {
		err := r.callbacks.OnOpampConnectionSettings(ctx, settings.Opamp)
		// ... reports FAILED ConnectionSettingsStatus on error
	} else {
		r.logger.Debugf(ctx, "Ignoring Opamp, agent does not have AcceptsOpAMPConnectionSettings capability")
	}
}
```

Notice the two-step behavior:

1. If `ReportsHeartbeat` (`0x2000`) is set, `opamp-go` immediately calls `r.sender.SetHeartbeatInterval(interval)` directly on the active transport sender. `opampextension` does not need a custom callback for this.
2. Immediately afterward, `opamp-go` checks `AcceptsOpAMPConnectionSettings` (`0x0100`). Because `opampextension` never advertises `AcceptsOpAMPConnectionSettings` or `ReportsConnectionSettingsStatus` (`0x8000`), `opamp-go` logs `"Ignoring Opamp, agent does not have AcceptsOpAMPConnectionSettings capability"` at `debug` level and sends **no** `ConnectionSettingsStatus` back to the server.

```mermaid
sequenceDiagram
    participant C as Collector (opamp extension)
    participant P as opamp-go receivedProcessor
    participant S as OpAMP Server

    C->>S: AgentToServer (caps=0x6805, ReportsHeartbeat=true)
    S->>P: ServerToAgent (ConnectionSettingsOffers: hash=H1, heartbeat_interval_seconds=2)
    P->>P: connectionSettingsHashChanged(H1) == true
    P->>P: ReportsHeartbeat set -> sender.SetHeartbeatInterval(2s)
    P->>P: AcceptsOpAMPConnectionSettings unset -> debug log Ignoring Opamp (no ACK sent)
    Note over C,S: No ConnectionSettingsStatus message is returned
    loop Every 2s while idle
        C->>S: AgentToServer (instance_uid, seq++, caps=0x6805)
        S-->>C: ServerToAgent (instance_uid)
    end
```

### 3. WebSocket and HTTP Handle Timer Updates and `0` Differently

Inside `opamp-go v0.25.0`, `SetHeartbeatInterval` behaves differently depending on whether you configured `server.ws` or `server.http`.

```mermaid
flowchart TD
    A["ServerToAgent with ConnectionSettingsOffers.Opamp"] --> B{"Hash changed or empty?"}
    B -- "No (same non-empty hash)" --> C["Skip processing (debug log: hash unchanged)"]
    B -- "Yes" --> D{"Agent has ReportsHeartbeat (0x2000)?"}
    D -- "No" --> E["Ignore offer (stays at 30s WS / local polling_interval HTTP)"]
    D -- "Yes" --> F{"Transport type"}

    F -- "WebSocket (WSSender)" --> G{"interval == 0?"}
    G -- "Yes (0s)" --> H["heartbeatIntervalMs = 0; shouldSendHeartbeat() returns nil -> Heartbeats DISABLED"]
    G -- "No (> 0s)" --> I["heartbeatIntervalMs = d; signal heartbeatIntervalUpdated -> Immediate timer reset"]

    F -- "Plain HTTP (HTTPSender)" --> J{"interval <= 0?"}
    J -- "Yes (0s)" --> K["Error log: must be greater than zero -> Keep previous polling_interval"]
    J -- "No (> 0s)" --> L["pollingIntervalMs = d -> Applied on next polling loop iteration"]
```

Let's compare the two transports side by side.

| Behavior (`opampextension v0.166.0` + `opamp-go v0.25.0`) | WebSocket (`server.ws`) | Plain HTTP (`server.http`) |
| --- | --- | --- |
| Local interval config option | None (hardcoded `30s` default in `WSSender`) | `server.http.polling_interval` (default `30s`) |
| Server offers `heartbeat_interval_seconds > 0` | Replaces heartbeat timer immediately via `heartbeatIntervalUpdated` channel | Replaces `pollingIntervalMs`; active immediately after the current HTTP response completes |
| Server offers `heartbeat_interval_seconds == 0` | **Disables heartbeats completely** (`shouldSendHeartbeat()` returns `nil`) | **Rejected with error log** (`heartbeat interval for httpclient must be greater than zero`); keeps previous interval |
| Can server shorten a long interval immediately? | Yes - full-duplex server push triggers `heartbeatIntervalUpdated` immediately | No - half-duplex; server must wait until the next poll or next agent state change |
| When `reports_heartbeat: false` | Still sends heartbeats every `30s`, ignores server offers | Still polls at `polling_interval`, ignores server offers |
| When any non-heartbeat `AgentToServer` is sent | Resets `heartbeatTimer` to full interval | Cancels `pollingTimer`, completes roundtrip, starts fresh `pollingTimer` |
| Survives WebSocket reconnect? | Yes (`WSSender.heartbeatIntervalMs` persists across reconnects in-process) | N/A (stateless per-POST; `HTTPSender.pollingIntervalMs` persists in-process) |
| Survives Collector restart? | No (reverts to `30s` until server re-offers) | No (reverts to `polling_interval` until server re-offers) |

---

## Collector `opamp` Extension vs. OpAMP Supervisor

If you also run the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/supervisor.go) (which gained `reports_heartbeat: true` earlier in [PR #42533](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/42533)), be aware of how its [configuration](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/config.go) and connection-settings callbacks differ when rolling out server-side heartbeat policies across mixed fleets:

| Aspect (`v0.166.0`) | Collector `opamp` Extension | OpAMP Supervisor |
| --- | --- | --- |
| `capabilities.reports_heartbeat` default | `true` (added in `v0.164.0`) | `true` (added in PR `#42533`) |
| `AcceptsOpAMPConnectionSettings` | Not supported | Optional capability (default `false`; restarts OpAMP client on offer when `true`) |
| `ConnectionSettingsStatus` acknowledgement | Never sent (`ReportsConnectionSettingsStatus` not implemented) | Never sent in `v0.166.0` (`ReportsConnectionSettingsStatus` not exposed in Supervisor config) |
| Handling of `heartbeat_interval_seconds: 0` | Passed directly to `opamp-go` (disables WS, errors on HTTP) | With default `accepts_opamp_connection_settings: false`, passed directly to `opamp-go`; when `true`, `onOpampConnectionSettings` guards `> 0` before saving `s.heartbeatIntervalSeconds` and restarting the OpAMP client |
| Local interval config in YAML | `server.http.polling_interval` for HTTP only; none for WS | None (`heartbeatIntervalSeconds` defaults to `30` in code until overridden by server offer) |

If you manage Collectors through the Supervisor and also enable local extensions or TLS rotation, see our related guides on [keeping the OpAMP extension when adding local Collector extensions](https://oneuptime.com/blog/post/2026-12-03-opamp-keep-extension-local-extensions/view) and [preserving TLS server verification when OpAMP connection settings change](https://oneuptime.com/blog/post/2026-12-03-opamp-preserve-tls-server-verification/view).

---

## Four Silent Traps That Break Heartbeat Negotiation

Before building the verification harness, watch out for four subtle failure modes we confirmed directly against `opampextension v0.166.0` and `opamp-go v0.25.0`.

### Trap 1: Reusing `ConnectionSettingsOffers.Hash` When Changing the Interval

In `receivedProcessor.ProcessReceivedMessage`, `opamp-go` caches `LastConnectionSettingsHash` and skips the entire `ConnectionSettingsOffers` message when the incoming non-empty hash matches the previously processed hash:

```text
Skipping ConnectionSettings processing, hash unchanged
```

If your OpAMP server computes `ConnectionSettingsOffers.Hash` only from the endpoint URL and TLS bundle - omitting `HeartbeatIntervalSeconds` - then changing a Collector's heartbeat from `60s` to `10s` later in the connection will be **silently skipped**. Always include `HeartbeatIntervalSeconds` in the hash calculation (or generate a distinct hash per offer).

### Trap 2: Sending an `OpAMPConnectionSettings` Struct Without Setting `HeartbeatIntervalSeconds`

In protobuf (`proto3`), an unset `uint64` field encodes as `0`. If your OpAMP server sends `ConnectionSettingsOffers.Opamp` for another reason (for example, rotating headers or certificates for Supervisor agents) and leaves `HeartbeatIntervalSeconds` unset (`0`):

- WebSocket `opampextension` agents interpret `0` as "disable heartbeats" and go silent until a state change occurs.
- HTTP `opampextension` agents log an error on every offer (`Failed to set heartbeat interval: heartbeat interval for httpclient must be greater than zero`) and keep their old polling interval.

Always populate `HeartbeatIntervalSeconds` explicitly whenever `ConnectionSettingsOffers.Opamp` is non-nil.

### Trap 3: Treating Missing `ConnectionSettingsStatus` or the `Ignoring Opamp` Debug Log as Failure

Because `opampextension` does not set `AcceptsOpAMPConnectionSettings` or `ReportsConnectionSettingsStatus`, you will always see:

- `msg.ConnectionSettingsStatus == nil` on subsequent `AgentToServer` messages, and
- `Ignoring Opamp, agent does not have AcceptsOpAMPConnectionSettings capability` in Collector debug logs.

Neither indicates that the heartbeat interval failed to apply.

### Trap 4: Non-Heartbeat Status Messages Resetting the Timer (and Fleet Sizing Extremes)

Per the OpAMP specification, **any** `AgentToServer` message with `instance_uid` set counts as a valid heartbeat and resets the interval clock from zero. During Collector startup or during a flapping exporter health state, `health`, `effective_config`, or `available_components` updates will arrive faster than the heartbeat interval and push out the next pure heartbeat.

Also choose production intervals deliberately:

- **Too low (e.g., `1s` - `5s` across thousands of agents):** A 5,000-Collector fleet at `2s` produces 2,500 OpAMP protobuf messages per second continuously - and an even sharper thundering herd after a server rollout.
- **Too high (e.g., `300s` with a `90s` liveness timeout or over HTTP):** Your server will falsely mark healthy agents offline if its stale-agent timeout is not strictly greater than `heartbeat_interval_seconds` (use at least `2.5x` to `3x` the offered interval). Over plain HTTP, a `300s` interval also delays server-to-agent remote commands or restarts by up to five minutes.

---

## Step-by-Step Empirical Verification Harness

To verify with certainty that your Collector binary and configuration honor server-requested heartbeat intervals, run a lightweight two-phase Go OpAMP verification server against the Collector.

```mermaid
flowchart LR
    C["OTel Collector (opamp extension: WS or HTTP)"] -- "1. AgentToServer (caps bitmask)" --> V["verify-heartbeat Go Server (:4320/v1/opamp)"]
    V -- "2. Phase 1 offer (2s, hash1)" --> C
    C -- "3. Pure heartbeats (~2.0s deltas)" --> V
    V -- "4. Phase 2 offer (1s, hash2)" --> C
    C -- "5. Pure heartbeats (~1.0s deltas)" --> V
    V --> R["PASS (exit 0) or FAIL (exit 1)"]
```

One crucial design rule when writing any dual-transport OpAMP server or verifier (see also our full guide on [building a custom OpAMP server in Go using opamp-go](https://oneuptime.com/blog/post/2026-02-06-build-custom-opamp-server-go-opamp-go-library/view)): **key per-agent state by `InstanceUid`, not by `servertypes.Connection`**. WebSocket reuses one `Connection` for the lifetime of the socket, whereas plain HTTP invokes `OnConnecting` and creates a brand-new `Connection` on every single `POST`.

### 1. Create the Standalone Go Verifier

Initialize a small Go module and install `github.com/open-telemetry/opamp-go@v0.25.0` and `github.com/google/uuid`:

```bash
mkdir -p opamp-heartbeat-verifier && cd opamp-heartbeat-verifier || exit 1
go mod init opamp-heartbeat-verifier
go get github.com/open-telemetry/opamp-go@v0.25.0 github.com/google/uuid@v1.6.0
```

Save the following verifier as `main.go`. It listens on a single endpoint for **both** WebSocket (`ws://`) and plain HTTP (`http://`), decodes the agent's capability bitmask, filters out non-heartbeat state updates (while still tracking their timestamp because they reset the agent's timer), verifies Phase 1 (`2s`), sends a fresh hash for Phase 2 (`1s`), and exits `0` on pass or `1` on failure.

```go
package main

import (
	"context"
	"crypto/sha256"
	"flag"
	"fmt"
	"log"
	"math"
	"net/http"
	"os"
	"strings"
	"sync"
	"time"

	"github.com/google/uuid"
	"github.com/open-telemetry/opamp-go/protobufs"
	"github.com/open-telemetry/opamp-go/server"
	servertypes "github.com/open-telemetry/opamp-go/server/types"
)

type agentState struct {
	transport    string
	caps         protobufs.AgentCapabilities
	phase        int
	lastAt       time.Time
	phase1Deltas []time.Duration
	phase2Deltas []time.Duration
}

type verifier struct {
	phase1Secs uint64
	phase2Secs uint64
	samples    int
	tolerance  time.Duration

	mu     sync.Mutex
	agents map[uuid.UUID]*agentState
	doneCh chan error
	done   bool
}

func offerHash(label string, interval uint64) []byte {
	sum := sha256.Sum256([]byte(fmt.Sprintf("%s:%d", label, interval)))
	return sum[:]
}

func classifyMessage(msg *protobufs.AgentToServer) string {
	var fields []string
	if msg.GetAgentDescription() != nil {
		fields = append(fields, "agent_description")
	}
	if msg.GetHealth() != nil {
		fields = append(fields, "health")
	}
	if msg.GetEffectiveConfig() != nil {
		fields = append(fields, "effective_config")
	}
	if msg.GetAvailableComponents() != nil {
		fields = append(fields, "available_components")
	}
	if msg.GetConnectionSettingsStatus() != nil {
		fields = append(fields, "connection_settings_status")
	}
	if msg.GetAgentDisconnect() != nil {
		fields = append(fields, "agent_disconnect")
	}
	if len(fields) == 0 {
		return "pure_heartbeat"
	}
	return "state_update(" + strings.Join(fields, ",") + ")"
}

func (v *verifier) finish(err error) {
	if !v.done {
		v.done = true
		v.doneCh <- err
	}
}

func (v *verifier) checkDeltas(phase int, expectedSecs uint64, deltas []time.Duration) error {
	expected := time.Duration(expectedSecs) * time.Second
	for i, d := range deltas {
		diff := time.Duration(math.Abs(float64(d - expected)))
		if diff > v.tolerance {
			return fmt.Errorf("phase %d sample %d: expected %v (+/-%v), observed %v",
				phase, i+1, expected, v.tolerance, d.Round(time.Millisecond))
		}
	}
	return nil
}

func (v *verifier) onMessage(transport string, msg *protobufs.AgentToServer) *protobufs.ServerToAgent {
	now := time.Now()
	uid, err := uuid.FromBytes(msg.GetInstanceUid())
	if err != nil {
		log.Printf("ignoring message with invalid instance_uid: %v", err)
		return &protobufs.ServerToAgent{InstanceUid: msg.GetInstanceUid()}
	}

	v.mu.Lock()
	defer v.mu.Unlock()

	resp := &protobufs.ServerToAgent{InstanceUid: msg.GetInstanceUid()}
	if v.done {
		return resp
	}
	kind := classifyMessage(msg)

	st, exists := v.agents[uid]
	if !exists {
		caps := protobufs.AgentCapabilities(msg.GetCapabilities())
		hasHeartbeat := caps&protobufs.AgentCapabilities_AgentCapabilities_ReportsHeartbeat != 0
		hasAcceptsOpAMP := caps&protobufs.AgentCapabilities_AgentCapabilities_AcceptsOpAMPConnectionSettings != 0
		hasConnStatus := caps&protobufs.AgentCapabilities_AgentCapabilities_ReportsConnectionSettingsStatus != 0

		log.Printf("agent=%s transport=%s caps=0x%04x ReportsHeartbeat=%t AcceptsOpAMPConnectionSettings=%t ReportsConnectionSettingsStatus=%t kind=%s",
			uid, transport, uint64(caps), hasHeartbeat, hasAcceptsOpAMP, hasConnStatus, kind)

		st = &agentState{
			transport: transport,
			caps:      caps,
			phase:     1,
			lastAt:    now,
		}
		v.agents[uid] = st

		if !hasHeartbeat {
			v.finish(fmt.Errorf("agent %s did not advertise ReportsHeartbeat (0x2000); caps=0x%04x", uid, uint64(caps)))
			return resp
		}

		log.Printf("agent=%s offering phase 1 heartbeat_interval_seconds=%d", uid, v.phase1Secs)
		resp.ConnectionSettings = &protobufs.ConnectionSettingsOffers{
			Hash: offerHash("phase1", v.phase1Secs),
			Opamp: &protobufs.OpAMPConnectionSettings{
				HeartbeatIntervalSeconds: v.phase1Secs,
			},
		}
		return resp
	}

	delta := now.Sub(st.lastAt)
	st.lastAt = now

	if kind != "pure_heartbeat" {
		log.Printf("agent=%s seq=%d delta=%v kind=%s (timer reset; excluding from heartbeat sample)",
			uid, msg.GetSequenceNum(), delta.Round(time.Millisecond), kind)
		return resp
	}

	if st.phase == 1 {
		st.phase1Deltas = append(st.phase1Deltas, delta)
		log.Printf("agent=%s phase=1 sample=%d/%d seq=%d delta=%v kind=%s",
			uid, len(st.phase1Deltas), v.samples, msg.GetSequenceNum(), delta.Round(time.Millisecond), kind)

		if len(st.phase1Deltas) >= v.samples {
			if err := v.checkDeltas(1, v.phase1Secs, st.phase1Deltas); err != nil {
				v.finish(err)
				return resp
			}
			if v.phase2Secs == 0 {
				v.finish(nil)
				return resp
			}
			st.phase = 2
			log.Printf("agent=%s phase 1 PASSED; offering phase 2 heartbeat_interval_seconds=%d (new hash)",
				uid, v.phase2Secs)
			resp.ConnectionSettings = &protobufs.ConnectionSettingsOffers{
				Hash: offerHash("phase2", v.phase2Secs),
				Opamp: &protobufs.OpAMPConnectionSettings{
					HeartbeatIntervalSeconds: v.phase2Secs,
				},
			}
		}
		return resp
	}

	st.phase2Deltas = append(st.phase2Deltas, delta)
	log.Printf("agent=%s phase=2 sample=%d/%d seq=%d delta=%v kind=%s",
		uid, len(st.phase2Deltas), v.samples, msg.GetSequenceNum(), delta.Round(time.Millisecond), kind)

	if len(st.phase2Deltas) >= v.samples {
		v.finish(v.checkDeltas(2, v.phase2Secs, st.phase2Deltas))
	}
	return resp
}

func main() {
	listen := flag.String("listen", "127.0.0.1:4320", "address to listen on")
	path := flag.String("path", "/v1/opamp", "OpAMP HTTP/WebSocket path")
	phase1 := flag.Uint64("phase1", 2, "first offered heartbeat_interval_seconds")
	phase2 := flag.Uint64("phase2", 1, "second offered heartbeat_interval_seconds (0 to skip phase 2)")
	samples := flag.Int("samples", 3, "pure heartbeat samples to measure per phase")
	tolerance := flag.Duration("tolerance", 400*time.Millisecond, "allowed jitter around offered interval")
	timeout := flag.Duration("timeout", 25*time.Second, "overall verification timeout")
	flag.Parse()

	v := &verifier{
		phase1Secs: *phase1,
		phase2Secs: *phase2,
		samples:    *samples,
		tolerance:  *tolerance,
		agents:     make(map[uuid.UUID]*agentState),
		doneCh:     make(chan error, 1),
	}

	srv := server.New(nil)
	err := srv.Start(server.StartSettings{
		ListenEndpoint: *listen,
		ListenPath:     *path,
		Settings: server.Settings{
			Callbacks: servertypes.Callbacks{
				OnConnecting: func(r *http.Request) servertypes.ConnectionResponse {
					transport := "http"
					if strings.EqualFold(r.Header.Get("Upgrade"), "websocket") {
						transport = "ws"
					}
					return servertypes.ConnectionResponse{
						Accept: true,
						ConnectionCallbacks: servertypes.ConnectionCallbacks{
							OnMessage: func(_ context.Context, _ servertypes.Connection, msg *protobufs.AgentToServer) *protobufs.ServerToAgent {
								return v.onMessage(transport, msg)
							},
						},
					}
				},
			},
		},
	})
	if err != nil {
		log.Fatalf("failed to start OpAMP verification server: %v", err)
	}
	log.Printf("OpAMP heartbeat verifier listening on %s%s (phase1=%ds phase2=%ds samples=%d)",
		*listen, *path, *phase1, *phase2, *samples)

	var result error
	select {
	case result = <-v.doneCh:
	case <-time.After(*timeout):
		result = fmt.Errorf("timed out after %v waiting for heartbeats (agent may still be on 30s default)", *timeout)
	}

	stopCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	_ = srv.Stop(stopCtx)

	if result != nil {
		log.Printf("RESULT: FAIL - %v", result)
		os.Exit(1)
	}
	log.Printf("RESULT: PASS - collector honored server-requested heartbeat intervals")
}
```

Resolve transitive `go.sum` entries and build the binary:

```bash
go mod tidy
go build -o verify-heartbeat .
```

### 2. Configure Test Collector Profiles (WebSocket and HTTP)

Create a minimal WebSocket Collector config (`collector-ws.yaml`):

```yaml
extensions:
  opamp:
    server:
      ws:
        endpoint: ws://127.0.0.1:4320/v1/opamp
    capabilities:
      reports_heartbeat: true

receivers:
  nop:

exporters:
  nop:

service:
  extensions: [opamp]
  pipelines:
    traces:
      receivers: [nop]
      exporters: [nop]
```

And a plain HTTP Collector config (`collector-http.yaml`) with an explicit `30s` local `polling_interval` to prove the server offer overrides it:

```yaml
extensions:
  opamp:
    server:
      http:
        endpoint: http://127.0.0.1:4320/v1/opamp
        polling_interval: 30s
    capabilities:
      reports_heartbeat: true

receivers:
  nop:

exporters:
  nop:

service:
  extensions: [opamp]
  pipelines:
    traces:
      receivers: [nop]
      exporters: [nop]
```

Keep `capabilities.reports_health` at its default (`true`) when running a full Collector binary on `v0.166.0`. In [`extension/opampextension/opamp_agent.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/opamp_agent.go), `componentStatusCh` is only initialized when `reports_health` is enabled, while `opampAgent.Changed()` still receives component-status notifications from the Collector service - so setting `reports_health: false` in a full Collector causes startup to block on a `nil` channel send (upstream's [`extension/opampextension/heartbeat_test.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/heartbeat_test.go) avoids that hook only because it runs the extension directly against `componenttest.NewNopHost()`). Our verifier automatically logs and skips startup `state_update(...)` frames while resetting `lastAt`.

### 3. Run the Verification Against WebSocket, HTTP, and Disabled Agents

Start the verifier in one terminal:

```bash
./verify-heartbeat -listen 127.0.0.1:4320 -phase1 2 -phase2 1 -samples 2
```

In another terminal, start your Collector (`v0.164.0+`, verified here against a Collector service running `opampextension@v0.166.0`):

```bash
otelcol-contrib --config=collector-ws.yaml
```

**Observed output for WebSocket (`reports_heartbeat: true`):**

```text
2026/12/07 01:44:12 OpAMP heartbeat verifier listening on 127.0.0.1:4320/v1/opamp (phase1=2s phase2=1s samples=2)
2026/12/07 01:44:12 agent=01a24e2c-403d-769f-9fb2-5f6e0e9bae56 transport=ws caps=0x6805 ReportsHeartbeat=true AcceptsOpAMPConnectionSettings=false ReportsConnectionSettingsStatus=false kind=state_update(agent_description,health,effective_config,available_components)
2026/12/07 01:44:12 agent=01a24e2c-403d-769f-9fb2-5f6e0e9bae56 offering phase 1 heartbeat_interval_seconds=2
2026/12/07 01:44:14 agent=01a24e2c-403d-769f-9fb2-5f6e0e9bae56 phase=1 sample=1/2 seq=1 delta=2.007s kind=pure_heartbeat
2026/12/07 01:44:16 agent=01a24e2c-403d-769f-9fb2-5f6e0e9bae56 phase=1 sample=2/2 seq=2 delta=2.008s kind=pure_heartbeat
2026/12/07 01:44:16 agent=01a24e2c-403d-769f-9fb2-5f6e0e9bae56 phase 1 PASSED; offering phase 2 heartbeat_interval_seconds=1 (new hash)
2026/12/07 01:44:17 agent=01a24e2c-403d-769f-9fb2-5f6e0e9bae56 phase=2 sample=1/2 seq=3 delta=1.005s kind=pure_heartbeat
2026/12/07 01:44:18 agent=01a24e2c-403d-769f-9fb2-5f6e0e9bae56 phase=2 sample=2/2 seq=4 delta=1.002s kind=pure_heartbeat
2026/12/07 01:44:18 RESULT: PASS - collector honored server-requested heartbeat intervals
```

**Observed output for plain HTTP (`reports_heartbeat: true`, local `polling_interval: 30s`):**

```text
2026/12/07 01:44:19 OpAMP heartbeat verifier listening on 127.0.0.1:4320/v1/opamp (phase1=2s phase2=1s samples=2)
2026/12/07 01:44:20 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a transport=http caps=0x6805 ReportsHeartbeat=true AcceptsOpAMPConnectionSettings=false ReportsConnectionSettingsStatus=false kind=state_update(agent_description,health,available_components)
2026/12/07 01:44:20 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a offering phase 1 heartbeat_interval_seconds=2
2026/12/07 01:44:20 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a seq=1 delta=2ms kind=state_update(health,effective_config) (timer reset; excluding from heartbeat sample)
2026/12/07 01:44:22 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a phase=1 sample=1/2 seq=2 delta=2.003s kind=pure_heartbeat
2026/12/07 01:44:24 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a phase=1 sample=2/2 seq=3 delta=2.004s kind=pure_heartbeat
2026/12/07 01:44:24 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a phase 1 PASSED; offering phase 2 heartbeat_interval_seconds=1 (new hash)
2026/12/07 01:44:25 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a phase=2 sample=1/2 seq=4 delta=1.005s kind=pure_heartbeat
2026/12/07 01:44:26 agent=01a24e2c-5d86-703a-a0a6-608eaf265e3a phase=2 sample=2/2 seq=5 delta=1.007s kind=pure_heartbeat
2026/12/07 01:44:26 RESULT: PASS - collector honored server-requested heartbeat intervals
```

**Observed output when `reports_heartbeat: false` (or on Collector `<= v0.163.0`):**

```text
2026/12/07 01:44:27 OpAMP heartbeat verifier listening on 127.0.0.1:4320/v1/opamp (phase1=2s phase2=1s samples=2)
2026/12/07 01:44:27 agent=01a24e2c-7ad6-7b10-982a-351bb971678c transport=ws caps=0x4805 ReportsHeartbeat=false AcceptsOpAMPConnectionSettings=false ReportsConnectionSettingsStatus=false kind=state_update(agent_description,health,effective_config,available_components)
2026/12/07 01:44:27 RESULT: FAIL - agent 01a24e2c-7ad6-7b10-982a-351bb971678c did not advertise ReportsHeartbeat (0x2000); caps=0x4805
```

Notice three concrete facts proven by those runs:

1. `AcceptsOpAMPConnectionSettings=false` and `ReportsConnectionSettingsStatus=false` on all three runs - confirming that `ReportsHeartbeat=true` (`0x6805` vs `0x4805`) alone drives interval negotiation.
2. On HTTP, after the startup `state_update(health,effective_config)` frame reset the timer at `seq=1`, the local `polling_interval: 30s` dropped immediately to `2.003s` and then `1.005s` once the server returned the offers.
3. Pure heartbeat frames carry an empty payload other than `instance_uid`, an incrementing `sequence_num`, and `capabilities`.

### 4. Automated CI Check for Custom Collector Distributions

If you build a custom OpenTelemetry Collector with `ocb` (OpenTelemetry Collector Builder), you can gate releases in CI with an in-process Go test that spins up `opampextension.NewFactory()` against `opamp-go/server`, asserts `caps & AgentCapabilities_ReportsHeartbeat != 0`, verifies both WebSocket and HTTP interval changes, and catches accidental downgrades of `opampextension` or `opamp-go`. You can also verify the hash-change and zero-interval edge cases in the same suite (modeled on [`extension/opampextension/heartbeat_test.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/heartbeat_test.go)).

---

## Diagnostic Decision Tree and Verification Outcomes Matrix

When a production fleet ignores a new heartbeat policy, walk through this diagnostic flow from capability bitmask down to transport edge cases:

```mermaid
flowchart TD
    S["Fleet heartbeats not matching server interval"] --> Q1{"Collector opampextension >= v0.164.0?"}
    Q1 -- "No (<= v0.163.0)" --> F1["Upgrade Collector to v0.164.0+ (v0.166.0 recommended)"]
    Q1 -- "Yes" --> Q2{"AgentToServer.capabilities & 0x2000 != 0?"}
    Q2 -- "No" --> F2["Remove capabilities.reports_heartbeat: false from Collector config"]
    Q2 -- "Yes" --> Q3{"Did ConnectionSettingsOffers.hash change?"}
    Q3 -- "No" --> F3["Include heartbeat_interval_seconds in ConnectionSettingsOffers.hash"]
    Q3 -- "Yes" --> Q4{"Was heartbeat_interval_seconds == 0?"}
    Q4 -- "Yes" --> F4["WS disabled heartbeats; HTTP logged error and kept old interval -> send > 0"]
    Q4 -- "No (> 0)" --> Q5{"Using HTTP after a long prior interval?"}
    Q5 -- "Yes" --> F5["Wait for current HTTP polling_interval to elapse before offer is pulled"]
    Q5 -- "No" --> F6["Check for health/config flapping resetting the timer before heartbeat fires"]
```

Use the table below to map observed verifier output and Collector logs directly to root cause:

| Verification Outcome | `capabilities & 0x2000` | Observed Wire Delta | Collector Log Signal | Root Cause and Fix |
| --- | --- | --- | --- | --- |
| **Honored (WS and HTTP)** | `true` (`0x6805` default) | Matches offered seconds (`+/- jitter`) | Debug log `Ignoring Opamp...` is normal; no error logs | Working as designed. Ignore missing `ConnectionSettingsStatus`. |
| **Ignored - Missing Capability** | `false` (`0x4805` default) | Stuck at `30s` (WS) or local `polling_interval` (HTTP) | No error; offer silently skipped | Collector is `<= v0.163.0` or has `capabilities.reports_heartbeat: false`. Upgrade or set `true`. |
| **Ignored - Duplicate Hash** | `true` | Keeps previous negotiated interval | Debug log: `Skipping ConnectionSettings processing, hash unchanged` | Server reused `ConnectionSettingsOffers.Hash`. Hash `heartbeat_interval_seconds` into the offer hash. |
| **Disabled on WS / Rejected on HTTP** | `true` | WS: stops sending heartbeats; HTTP: keeps old interval | HTTP error: `Failed to set heartbeat interval: heartbeat interval for httpclient must be greater than zero` | Server sent `heartbeat_interval_seconds: 0` (often an omitted `proto3` `uint64` field). Always set a positive value. |
| **Delayed Adoption on HTTP** | `true` | One long gap equal to previous interval, then new cadence | Normal | Plain HTTP is half-duplex; the server cannot push until the agent's next poll. |
| **Faster Than Offered Cadence** | `true` | Shorter irregular deltas with `health` or `effective_config` populated | Component status or config reload logs | Non-heartbeat `AgentToServer` messages reset the timer. Stabilize flapping components and filter `pure_heartbeat` frames. |

---

## Production Configuration and Fleet Observability with OneUptime

Once you have verified heartbeat negotiation against your Collector build, wire the `opamp` extension cleanly alongside your telemetry pipelines exporting to [OneUptime via OTLP](https://oneuptime.com/docs/en/telemetry/open-telemetry).

Below is a production-ready Collector configuration (`v0.166.0`) using the canonical `otlp_http` exporter pointing to `https://oneuptime.com/otlp` and `opamp` over authenticated TLS WebSockets with `reports_heartbeat: true` explicitly documented:

```yaml
extensions:
  opamp:
    server:
      ws:
        endpoint: wss://opamp.internal.example.com:4320/v1/opamp
        tls:
          ca_file: /etc/otelcol/certs/opamp-ca.pem
        headers:
          Authorization: "Bearer ${env:OPAMP_AGENT_TOKEN}"
    capabilities:
      reports_effective_config: true
      reports_health: true
      reports_available_components: true
      reports_heartbeat: true
    agent_description:
      include_resource_attributes: true
      non_identifying_attributes:
        deployment.environment.name: production
        fleet.tier: edge-gateway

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
  batch:
    timeout: 5s

exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}

service:
  extensions: [opamp]
  telemetry:
    logs:
      level: info
    metrics:
      level: normal
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/oneuptime]
```

To confirm heartbeat policies keep working after rollout across your entire fleet, instrument your OpAMP server and Collector logs into OneUptime:

- **Alert on invalid zero-interval offers:** Forward Collector stderr logs to OneUptime and create a [OneUptime Logs Monitor](https://oneuptime.com/docs/en/monitor/logs-monitor) matching `"Failed to set heartbeat interval"`. That catches an accidental `heartbeat_interval_seconds: 0` offer sent to HTTP agents within seconds.
- **Verify fleet-wide cadence reduction:** Emit per-agent heartbeat counts and inter-arrival histograms from your OpAMP server over OTLP to `https://oneuptime.com/otlp` and watch them with a [OneUptime Metrics Monitor](https://oneuptime.com/docs/en/monitor/metrics-monitor). When you shift an idle fleet from `30s` to `120s`, you should immediately see a 4x drop in `opamp_server_messages_received_total` without a spike in stale agents.
- **Monitor OpAMP control-plane liveness independently:** Have your OpAMP server push periodic fleet-health summaries to a [OneUptime Incoming Request Monitor](https://oneuptime.com/docs/en/monitor/incoming-request-monitor) so you are paged even if the control plane itself stops receiving heartbeats.

---

## Summary Checklist

1. **Pin Collector `v0.164.0+` (`v0.166.0` verified):** Confirm `capabilities.reports_heartbeat` is `true` (default) and that `AgentToServer.capabilities` includes bit `0x2000`.
2. **Do not wait for `ConnectionSettingsStatus`:** `opampextension` does not advertise `AcceptsOpAMPConnectionSettings` or `ReportsConnectionSettingsStatus`, and the `Ignoring Opamp` debug log is expected.
3. **Include `heartbeat_interval_seconds` in `ConnectionSettingsOffers.hash`:** Reusing the same non-empty hash causes `opamp-go` to skip the update.
4. **Never leave `heartbeat_interval_seconds` at `0` by accident:** `0` disables WebSocket heartbeats completely and fails with an error on HTTP.
5. **Verify empirically on the wire:** Run a two-phase OpAMP verifier keyed by `InstanceUid` to prove both initial adoption and live interval transitions across WebSocket and HTTP before rolling out fleet-wide.

## References

- [opentelemetry-collector-contrib Issue #51427 - Add ReportsHeartbeat capability support](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51427)
- [opentelemetry-collector-contrib PR #51426 - Add reports_heartbeat capability](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/51426)
- [extension/opampextension README (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/README.md)
- [extension/opampextension `config.go` (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/config.go)
- [extension/opampextension `heartbeat_test.go` (`v0.166.0`)](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/opampextension/heartbeat_test.go)
- [opamp-go `receivedprocessor.go` (`v0.25.0`)](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/receivedprocessor.go)
- [opamp-go `wssender.go` (`v0.25.0`)](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/wssender.go)
- [opamp-go `httpsender.go` (`v0.25.0`)](https://github.com/open-telemetry/opamp-go/blob/v0.25.0/client/internal/httpsender.go)
- [OpAMP Specification (`main`)](https://github.com/open-telemetry/opamp-spec/blob/main/specification.md)
- [OneUptime OpenTelemetry Documentation](https://oneuptime.com/docs/en/telemetry/open-telemetry)
