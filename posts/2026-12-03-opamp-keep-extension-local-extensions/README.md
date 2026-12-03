# How to Keep the OpAMP Extension When Adding Collector Extensions Locally

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OpAMP, OpenTelemetry Collector, Configuration, Observability

Description: Add health_check, pprof and auth extensions in a local file under the OpAMP Supervisor without losing or hijacking the injected opamp extension.

You run the OpenTelemetry Collector under the [OpAMP Supervisor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/v0.166.0/cmd/opampsupervisor). The OpAMP server pushes pipelines, but some things belong to the host, not the fleet: a `health_check` endpoint for the local load balancer, a `pprof` endpoint for debugging, and an auth extension whose password lives on the box. So you put them in a local file and add it to `agent::config_files`.

Then one of two things happens. Either the extensions you added locally disappear from the running Collector, or the Collector starts but the Supervisor stops hearing from it and the server shows `Config apply timeout exceeded`. In both cases the root cause is the same: the `service::extensions` list and the `opamp` extension that the Supervisor injects into every Collector config.

This post explains how the Supervisor merges extensions in **v0.166.0**, the ways you can still break the injected `opamp` extension, and a layout that keeps your local extensions and the Supervisor link working. Everything below was run locally with the v0.166.0 Supervisor (the official release binary and a build from the `v0.166.0` tag) and the official `otelcol-contrib` 0.166.0 release against a small test OpAMP server. The Supervisor is alpha, so re-check this when you upgrade.

## Why the opamp Extension Matters

The Supervisor does not talk to the Collector through config files alone. It starts a small local OpAMP server and injects an `opamp` extension into the Collector config so the Collector connects back to it. The injected snippet is the [`opampextension.yaml` template](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/templates/opampextension.yaml) in the Supervisor source (a Go template, so the `{{...}}` placeholders are filled in before the merge):

```text
extensions:
  opamp:
    instance_uid: "{{.InstanceUid}}"
    server:
      ws:
        endpoint: "ws://127.0.0.1:{{.SupervisorPort}}/v1/opamp"
        tls:
          insecure: true
    ppid: {{.PID}}
    ppid_poll_interval: {{.PPIDPollInterval}}
    capabilities:
      reports_available_components: {{.ReportsAvailableComponents}}
{{- if .IncludeResourceAttributes}}
    agent_description:
      include_resource_attributes: true
{{- end}}

service:
  extensions: [opamp]
  telemetry:
    resource:
      attributes:
        - name: service.instance.id
          value: "{{.InstanceUid}}"
```

Through that connection the Collector reports its health and effective config, and the Supervisor uses the health to decide whether a remote config was applied. If the `opamp` extension is missing from `service::extensions`, or points somewhere else, the Supervisor is blind.

```mermaid
flowchart LR
    S["OpAMP server (fleet)"] -->|remote config| SUP["Supervisor"]
    SUP -->|"writes effective.yaml, starts process"| COL["Collector"]
    COL -->|"opamp extension: health, effective config"| SUP
    SUP -->|"status: APPLIED or FAILED"| S
```

## The Symptom: A Hijacked opamp Extension

Here is a local file that looks harmless. It was copied from an old standalone Collector config that used the OpAMP extension directly, so it still has an `opamp` block:

```yaml
# extensions-bad.yaml (do not use)
extensions:
  health_check:
    endpoint: 127.0.0.1:13133
  pprof:
    endpoint: 127.0.0.1:1777
  basic_auth/backend:
    client_auth:
      username: collector
      password: ${env:BACKEND_PASSWORD}
  opamp:
    server:
      ws:
        endpoint: wss://opamp.example.com/v1/opamp
service:
  extensions: [health_check, pprof, basic_auth/backend, opamp]
```

It was placed last in `config_files`, a common choice when you want local settings to win:

```yaml
agent:
  config_files:
    - $OWN_TELEMETRY_CONFIG
    - $OPAMP_EXTENSION_CONFIG
    - $REMOTE_CONFIG
    - ./extensions-bad.yaml
```

The merged `effective.yaml` now has the injected `opamp` extension, but with the endpoint replaced:

```text
    opamp:
        capabilities:
            reports_available_components: false
        instance_uid: 01a23b09-0290-7bea-a315-075884a302c1
        ppid: 93457
        ppid_poll_interval: 5s
        server:
            ws:
                endpoint: wss://opamp.example.com/v1/opamp
                tls:
                    insecure: true
```

The Collector itself starts fine. Its log, written by the Supervisor to `<storage::directory>/agent.log`, shows the extension trying to reach the wrong server (resource fields removed):

```text
{"level": "error", "caller": "opampextension@v0.166.0/opamp_agent.go:157", "msg": "Failed to connect to the OpAMP server", "otelcol.component.id": "opamp", "otelcol.component.kind": "extension", "error": "dial tcp: lookup opamp.example.com: no such host"}
```

On the OpAMP server side, the Supervisor reports the remote config as failed once the default 5 second `agent::config_apply_timeout` runs out. In our runs it looked like this (timestamps from the test server log):

```text
08:40:55 RemoteConfigStatus: status=RemoteConfigStatuses_APPLYING
08:41:00 RemoteConfigStatus: status=RemoteConfigStatuses_FAILED err="Config apply timeout exceeded"
```

No Collector health message arrives in between. The config itself was valid. The Supervisor simply never got a healthy report from the Collector, because the Collector was reporting to `opamp.example.com`.

```mermaid
sequenceDiagram
    participant Srv as OpAMP server
    participant Sup as Supervisor
    participant Col as Collector
    Srv->>Sup: remote config
    Sup->>Sup: merge config_files, local opamp block wins
    Sup->>Col: start with effective.yaml
    Col--xSup: opamp extension dials opamp.example.com instead
    Sup->>Sup: config_apply_timeout (5s) expires, no healthy report
    Sup->>Srv: FAILED, Config apply timeout exceeded
```

## How v0.166.0 Merges service::extensions

The other symptom, local extensions vanishing, comes from how YAML lists merge. The Collector's config library replaces lists by default: if two files both set `service::extensions`, the later one wins outright. That is exactly what GitHub issue [#32050](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/32050) reported in 2024: after a remote config was delivered, the user's `pprof` and other extensions were gone from `effective.yaml`. The issue was later closed automatically as inactive, so it is not a good guide to current behavior.

The v0.166.0 Supervisor no longer uses a plain merge for this key. Every file in `config_files` goes through `MergeConf` in [`supervisor/config/confmap.go`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/supervisor/config/confmap.go), which saves both extension lists before merging and then writes back their deduplicated union:

```go
// MergeConf merges incoming into base while preserving Supervisor-specific
// merge semantics that collector confmap does not provide by default.
// service extension lists are concatenated and resource attributes are
// merged by name.
func MergeConf(base, incoming *confmap.Conf) error {
	baseExtensions := getExtensions(base)
	incomingExtensions := getExtensions(incoming)
	// ...
	if err := base.Merge(incoming); err != nil {
		return err
	}
	// ...
	if len(baseExtensions) > 0 || len(incomingExtensions) > 0 {
		setExtensions(base, deduplicateExtensions(baseExtensions, incomingExtensions))
	}
	// ...
}
```

`deduplicateExtensions` keeps the first occurrence of each name, in merge order. So under the Supervisor:

| Key | Merge behavior in v0.166.0 |
|---|---|
| `service::extensions` | Union of all lists, deduplicated, first occurrence keeps its position |
| `service::telemetry::resource::attributes` | Merged by attribute `name`, later value wins |
| `extensions::<name>` (the settings) | Normal map merge: later files overwrite keys of earlier files |
| `service::pipelines::*::receivers` and other lists | Replaced by the later file |

That table is the whole story. The list of enabled extensions is safe. The settings of each extension are not: a later file that defines `extensions::opamp` changes the injected extension, which is what happened in the symptom above.

The order of `config_files` comes from the [Supervisor specification](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/cmd/opampsupervisor/specification/README.md). If you do not list the special entries yourself, the Supervisor adds them like this (see `addSpecialConfigFiles` in `supervisor/supervisor.go`):

```mermaid
flowchart TD
    A["$OWN_TELEMETRY_CONFIG (inserted at top)"] --> B["your config_files, in order"]
    B --> C["$OPAMP_EXTENSION_CONFIG (appended)"]
    C --> D["$REMOTE_CONFIG (appended, last)"]
    D --> E["effective.yaml"]
```

With that default order, the remote config comes after the injected `opamp` block. If the fleet config ever contains an `extensions::opamp` section, it overwrites the Supervisor's settings in the same way the local file did.

## Where It Still Goes Wrong

| Mistake | What you see | Fix |
|---|---|---|
| Local file defines `extensions::opamp` and sits after `$OPAMP_EXTENSION_CONFIG` | Collector logs `Failed to connect to the OpAMP server`, server gets `Config apply timeout exceeded` | Never define `opamp` in local files, and list `$OPAMP_EXTENSION_CONFIG` last |
| Remote config contains an `opamp` block (default order) | Same as above, triggered by a push instead of a local change | List `$OPAMP_EXTENSION_CONFIG` after `$REMOTE_CONFIG` |
| Testing locally with `otelcol-contrib --config a.yaml --config b.yaml` | Extensions from the first file are not started | Expected: plain Collector replaces lists, see the section below |
| Expecting the server to remove a local extension | `pprof` keeps running after a push without it | The list is a union, change the local file instead |
| Using deprecated component names | `"basicauth" alias is deprecated; use "basic_auth" instead` warnings | Use `basic_auth` and `otlp_http` in 0.166.0 |

## The Fix: A Layout That Keeps Both

### Step 1: Put host extensions in their own file

Define each extension and list it in `service::extensions`. Do not mention `opamp` at all:

```yaml
# /etc/otelcol/extensions.yaml
extensions:
  health_check:
    endpoint: 127.0.0.1:13133
  pprof:
    endpoint: 127.0.0.1:1777
  basic_auth/backend:
    client_auth:
      username: collector
      password: ${env:BACKEND_PASSWORD}

service:
  extensions: [health_check, pprof, basic_auth/backend]
```

The `${env:BACKEND_PASSWORD}` reference is not resolved by the Supervisor. `RetrieveURIAsConf` reads local files "without resolving embedded `${...}` values", so the placeholder lands in `effective.yaml` as is and the Collector resolves it at startup. Set the variable through `agent::env` or the service environment, and the secret never travels through the OpAMP server.

### Step 2: Order config_files so the injected block wins

```yaml
# /etc/otelcol/supervisor.yaml
server:
  endpoint: wss://opamp.example.com/v1/opamp

capabilities:
  accepts_remote_config: true
  reports_effective_config: true

storage:
  directory: /var/lib/otelcol/supervisor

agent:
  executable: /opt/otelcol/bin/otelcol-contrib
  env:
    BACKEND_PASSWORD: change-me
  config_files:
    - $OWN_TELEMETRY_CONFIG
    - /etc/otelcol/extensions.yaml
    - $REMOTE_CONFIG
    - $OPAMP_EXTENSION_CONFIG
```

Listing all three special entries turns off the automatic placement, and putting `$OPAMP_EXTENSION_CONFIG` last means the Supervisor's `opamp` settings overwrite any `opamp` keys that came from the local file or the remote config. The spec warns that these snippets "are essential for the Supervisor and Collector to work together", which is the reason to give the opamp snippet the final word.

If you also keep a compliance file that must beat the remote config (covered in [How to Keep Local Compliance Settings from Being Overwritten by OpAMP](https://oneuptime.com/blog/post/2026-12-03-opamp-local-compliance-config-precedence/view)), put it after `$REMOTE_CONFIG` and before `$OPAMP_EXTENSION_CONFIG`.

One limit: the last file only wins for keys it sets. A stray `opamp` block that adds keys the template does not set (for example a second `server` transport or extra headers) would still be merged in. Putting the opamp snippet last protects the endpoint and instance UID, but the safe rule is still to keep `opamp` out of every file except the one the Supervisor generates.

### Step 3: Let the remote config reference local extensions

The fleet config can now use the auth extension without knowing its password. Our remote config for the test:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  batch: {}
exporters:
  otlp_http:
    endpoint: https://otlp.backend.example.com
    auth:
      authenticator: basic_auth/backend
extensions:
  health_check:
    endpoint: 127.0.0.1:13133
service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp_http]
```

The remote config lists only `health_check`. With a plain list merge that list would replace the local one. In v0.166.0 it is merged into the union. The Supervisor's merge code has been reworked several times since #32050 was filed (most recently the move from koanf to `confmap` in [#49172](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/49172)), so on an older Supervisor check `effective.yaml` instead of assuming either behavior.

```mermaid
flowchart LR
    L["extensions.yaml: health_check, pprof, basic_auth/backend"] --> U["deduplicated union"]
    R["remote config: health_check"] --> U
    O["$OPAMP_EXTENSION_CONFIG: opamp"] --> U
    U --> F["service::extensions: health_check, pprof, basic_auth/backend, opamp"]
```

## Verify the Result

### Check effective.yaml

```bash
sed -n '/^extensions:/,/^processors:/p' /var/lib/otelcol/supervisor/effective.yaml
grep -A6 '^    extensions:' /var/lib/otelcol/supervisor/effective.yaml
```

Output from the test run:

```text
extensions:
    basic_auth/backend:
        client_auth:
            password: ${env:BACKEND_PASSWORD}
            username: collector
    health_check:
        endpoint: 127.0.0.1:13133
    opamp:
        capabilities:
            reports_available_components: false
        instance_uid: 01a23b0c-81a2-7284-b91e-84ebf96c17b8
        ppid: 98257
        ppid_poll_interval: 5s
        server:
            ws:
                endpoint: ws://127.0.0.1:63628/v1/opamp
                tls:
                    insecure: true
    pprof:
        endpoint: 127.0.0.1:1777
...
    extensions:
        - health_check
        - pprof
        - basic_auth/backend
        - opamp
```

Two things to confirm: `opamp` is in the list, and its `ws` endpoint points at `127.0.0.1` on the Supervisor's port (random unless you set `agent::opamp_server_port`), not at your fleet server.

### Check the extensions are running

```bash
curl -s 127.0.0.1:13133/
curl -s -o /dev/null -w "pprof: HTTP %{http_code}\n" 127.0.0.1:1777/debug/pprof/
grep '"Extension started."' /var/lib/otelcol/supervisor/agent.log
```

```text
{"status":"Server available","upSince":"2026-12-03T08:36:45.798407Z","uptime":"11.243882167s"}
pprof: HTTP 200
```

The `agent.log` lines show one `Extension started.` entry each for `pprof`, `health_check`, `opamp` and `basic_auth/backend`. The start order in the log is not the list order, so check for presence, not position.

### Check what the server sees

A working setup reports healthy and then `APPLIED`, well inside the apply timeout:

```text
RemoteConfigStatus: status=RemoteConfigStatuses_APPLYING
Health: healthy=false status="StatusStarting" last_error=""
Health: healthy=true status="StatusOK" last_error=""
RemoteConfigStatus: status=RemoteConfigStatuses_APPLIED
```

```mermaid
stateDiagram-v2
    [*] --> APPLYING: remote config received
    APPLYING --> APPLIED: Collector reports healthy via opamp extension
    APPLYING --> FAILED: no healthy report within config_apply_timeout
    FAILED --> [*]
    APPLIED --> [*]
```

If you see `FAILED` with `Config apply timeout exceeded` and a valid-looking config, check the `opamp` endpoint in `effective.yaml` first. For a slow or failing first start, the [bootstrap timeout post](https://oneuptime.com/blog/post/2026-12-03-opamp-supervisor-bootstrap-timeout/view) covers the other common cause.

## Testing Without the Supervisor Behaves Differently

It is tempting to test the layout by running the Collector directly with several `--config` flags. That does not reproduce Supervisor behavior, because the Collector's own merge replaces lists. With `main.yaml` enabling `zpages` and `local.yaml` enabling `health_check` and `pprof`:

```bash
otelcol-contrib --config main.yaml --config local.yaml
```

Only `pprof` and `health_check` start. `zpages` is defined but no longer in the list, so it is silently skipped. The Collector has an alpha feature gate, [`confmap.enableMergeAppendOption`](https://github.com/open-telemetry/opentelemetry-collector/issues/8754) (since v0.120.0), that appends `service::extensions` and the pipeline `receivers` and `exporters` lists instead:

```bash
otelcol-contrib --config main.yaml --config local.yaml \
  --feature-gates=confmap.enableMergeAppendOption
```

With the gate, all three extensions start. Its description says it "will not be stabilized 'as is'; the current behavior will remain the default", so do not build on it. Under the Supervisor you do not need it for extensions: the Supervisor hands the Collector a single `effective.yaml`, and the union already happened in `MergeConf`.

| How you run it | `service::extensions` from two files |
|---|---|
| Supervisor v0.166.0, any `config_files` order | Union, deduplicated |
| `otelcol-contrib` with multiple `--config` | Last file wins |
| `otelcol-contrib` with `confmap.enableMergeAppendOption` | Union, deduplicated |

## Sending the Data Somewhere Useful

Nothing here changes how you export telemetry. If the pipelines pushed by your OpAMP server send to [OneUptime](https://oneuptime.com/docs), the exporter is a normal `otlp_http` exporter pointed at the OneUptime OTLP endpoint with your ingestion key in the `x-oneuptime-token` header, so no auth extension is needed for that hop:

```yaml
exporters:
  otlp_http/oneuptime:
    endpoint: https://oneuptime.com/otlp
    headers:
      x-oneuptime-token: ${env:ONEUPTIME_TOKEN}
```

As with the backend password, set `ONEUPTIME_TOKEN` through `agent::env` so the Collector resolves it locally. The pattern above is still useful for anything that does need one, such as an internal gateway behind basic auth, and for the `health_check` and `pprof` endpoints you want on every host. For a refresher on the extension side, see [How to Configure the OpAMP Extension for Remote Collector Management](https://oneuptime.com/blog/post/2026-02-06-opamp-extension-remote-collector-management/view) and [How to Configure the pprof Extension in the OpenTelemetry Collector](https://oneuptime.com/blog/post/2026-02-06-pprof-extension-opentelemetry-collector/view).

## Checklist

| Check | Why |
|---|---|
| Local extension files never contain an `opamp` block | Map merge would change the injected extension |
| `config_files` lists all three special entries | Turns off automatic placement |
| `$OPAMP_EXTENSION_CONFIG` is the last entry | Supervisor settings win over local and remote `opamp` keys |
| Each local extension is both defined and listed | The list is unioned, the settings are not added for you |
| Secrets use `${env:...}` with `agent::env` | Resolved by the Collector, never sent through OpAMP |
| `effective.yaml` shows `opamp` pointing at `127.0.0.1` | Proves the Supervisor link is intact |
| Server shows `APPLIED` after a push | Proves the Collector reported healthy through the extension |

The short version: in v0.166.0 the Supervisor already keeps every extension name you list, so the real risk is not losing `opamp` from the list but letting some other file rewrite its settings. Keep `opamp` out of your files and list `$OPAMP_EXTENSION_CONFIG` last.
