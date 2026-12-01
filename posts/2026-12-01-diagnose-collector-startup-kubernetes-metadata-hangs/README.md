# Diagnose Collector Startup Hangs After Kubernetes Metadata Fails

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Kubernetes, Troubleshooting, Debugging

Description: Separate Kubernetes metadata cache failures from Collector startup deadlocks using bounded health checks, goroutine profiles, and a local API fixture.

Your Collector process is alive, its health endpoint keeps returning 503, and the configured metadata timeout has already passed. Increasing that timeout may only postpone the same failure.

There are two questions to answer: why Kubernetes metadata could not synchronize, and why the Collector did not finish failing startup. This guide reproduces that distinction on **Collector Contrib 0.166.0**, using a fake API bound to localhost and a disposable kubeconfig. No Kubernetes cluster or real credentials are needed for the lab.

## Identify the two failure paths

The [Kubernetes attributes processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/README.md) defaults to `wait_for_metadata: false`. Enabling it blocks startup until metadata synchronization completes; `wait_for_metadata_timeout` defaults to `10s`. The documented intent is to return an error when that wait expires.

[Issue 16309](https://github.com/open-telemetry/opentelemetry-collector/issues/16309) reported a second failure on 0.164.0. The timeout occurs, but reporting its fatal status blocks startup before the processor can return the error. As of December 1, 2026, the issue and proposed [fix PR 16335](https://github.com/open-telemetry/opentelemetry-collector/pull/16335) remain open. The local test below reproduced the blocking path on 0.166.0.

The pinned source explains the sequence. The processor's [`Start()` method](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/processor.go) reports fatal status after the cache wait fails. The [service host](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/internal/graph/host.go) synchronously sends that error to a channel. The [Collector](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/otelcol/collector.go) creates an unbuffered channel and receives from it only after startup returns.

```mermaid
sequenceDiagram
    participant S as Service startup
    participant K as Kubernetes processor
    participant A as Kubernetes API
    participant H as Status reporter
    S->>K: Start
    K->>A: Synchronize metadata cache
    A-->>K: Requests fail
    Note over K: Metadata wait expires
    K->>H: Report fatal status
    Note over H: Channel send blocks before Run loop starts
    Note over S,K: Start cannot return its error
```

This is a startup notification deadlock. A stuck shutdown routine would require different stack evidence; a process that never reaches readiness has not necessarily reached cleanup at all.

## Separate access errors from lifecycle evidence

Start with the earliest API errors, the exact distribution/version, the enabled feature gates, and the last successful startup stage.

| Observation | What to investigate |
| --- | --- |
| API 403 responses | Authorization for the requested resource, verb, and namespace |
| API 401 responses | Authentication material and identity |
| Certificate errors | API endpoint and CA/client certificate configuration |
| Connection failures or timeouts | API reachability, DNS, network policy, and service availability |
| Health 503 beyond the metadata timeout | Startup has not completed; this alone does not identify a deadlock |
| Repeated profiles blocked in the fatal-status channel send | Evidence matching the startup bug in this pinned version |

For an actual deployment, substitute an explicitly selected context, namespace, Pod, and container in these read-only commands:

```bash
kubectl --context=YOUR_CONTEXT --request-timeout=10s \
  -n observability logs YOUR_POD -c collector --timestamps --tail=200
kubectl --context=YOUR_CONTEXT --request-timeout=10s \
  -n observability logs YOUR_POD -c collector --previous --timestamps --tail=200
kubectl --context=YOUR_CONTEXT --request-timeout=10s \
  -n observability get pod YOUR_POD \
  -o jsonpath='{.spec.serviceAccountName}{"\n"}'
```

The previous-container logs are useful only when a previous instance exists. Test the observed permission failure with [`kubectl auth can-i`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/), for example:

```bash
kubectl --context=YOUR_CONTEXT --request-timeout=10s auth can-i list pods \
  --as=system:serviceaccount:observability:otel-collector -n lab
kubectl --context=YOUR_CONTEXT --request-timeout=10s auth can-i watch pods \
  --as=system:serviceaccount:observability:otel-collector -n lab
```

Impersonation requires permission. A successful authorization check also does not test the Collector Pod's network path or mounted credentials. Match checks to the processor's configured filters and extraction rules; additional metadata may require additional resource permissions. Use the processor's [RBAC guidance](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/k8sattributesprocessor/README.md#cluster-scoped-rbac) rather than granting cluster-admin.

## Reproduce the failure without a cluster

Create a fresh directory:

```bash
probe_dir=$(mktemp -d /tmp/otel-k8s-startup.XXXXXX)
cd "$probe_dir"
otelcol-contrib --version
```

Use Contrib 0.166.0 for this reproduction. Save `kubeconfig.yaml`; it contains only a loopback server and an empty dummy user:

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: loopback
    cluster:
      server: http://127.0.0.1:26443
contexts:
  - name: local-test
    context:
      cluster: loopback
      user: fake-user
current-context: local-test
users:
  - name: fake-user
    user: {}
```

Save `collector.yaml`. The short metadata timeout is for this lab. Both diagnostic endpoints are local, and internal metrics are disabled:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24318
processors:
  k8s_attributes:
    auth_type: kubeConfig
    context: local-test
    wait_for_metadata: true
    wait_for_metadata_timeout: 3s
    filter:
      namespace: lab
    extract:
      metadata: [k8s.pod.name, k8s.pod.uid, k8s.namespace.name]
    pod_association:
      - sources:
          - from: resource_attribute
            name: k8s.pod.uid
exporters:
  file/probe:
    path: ./logs.jsonl
extensions:
  health_check:
    endpoint: 127.0.0.1:23133
  pprof:
    endpoint: 127.0.0.1:21777
service:
  extensions: [health_check, pprof]
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      processors: [k8s_attributes]
      exporters: [file/probe]
```

Save `probe.py` and run `python3 probe.py`. It supplies the explicit kubeconfig to its child process, returns 403 from the fake API, collects two profiles, and stops its disposable Collector. Use unused ports for the fixture.

```python
import json
import os
import subprocess
import threading
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from pathlib import Path
from urllib.error import HTTPError, URLError
from urllib.request import ProxyHandler, build_opener

class DeniedAPI(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_GET(self):
        body = json.dumps({
            'apiVersion': 'v1', 'kind': 'Status', 'status': 'Failure',
            'reason': 'Forbidden', 'code': 403,
            'message': 'local fixture denies pod access',
        }).encode()
        self.send_response(403)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', str(len(body)))
        self.end_headers()
        self.wfile.write(body)

opener = build_opener(ProxyHandler({}))
def fetch(url):
    try:
        with opener.open(url, timeout=2) as response:
            return response.status, response.read()
    except HTTPError as error:
        return error.code, error.read()

api = ThreadingHTTPServer(('127.0.0.1', 26443), DeniedAPI)
thread = threading.Thread(target=api.serve_forever, daemon=True)
thread.start()
env = dict(os.environ, KUBECONFIG=str(Path('kubeconfig.yaml').resolve()))
process = None
try:
    subprocess.run(['otelcol-contrib', 'validate', '--config=collector.yaml'],
                   env=env, check=True, timeout=20)
    with open('collector.log', 'w') as output:
        process = subprocess.Popen(['otelcol-contrib', '--config=collector.yaml'],
                                   env=env, stdout=output, stderr=subprocess.STDOUT)
        deadline = time.monotonic() + 15
        while True:
            assert process.poll() is None, 'Collector exited; inspect collector.log'
            try:
                fetch('http://127.0.0.1:23133/')
                break
            except (OSError, URLError):
                assert time.monotonic() < deadline, 'Health endpoint startup timed out'
                time.sleep(0.1)
        time.sleep(5)
        for index in range(2):
            status, _ = fetch('http://127.0.0.1:23133/')
            code, profile = fetch('http://127.0.0.1:21777/debug/pprof/goroutine?debug=2')
            assert code == 200
            Path(f'goroutines-{index}.txt').write_bytes(profile)
            print('Health status:', status)
            time.sleep(1)
finally:
    if process is not None and process.poll() is None:
        process.terminate()
        try:
            process.wait(timeout=5)
        except subprocess.TimeoutExpired:
            process.kill()
            process.wait(timeout=5)
    api.shutdown()
    api.server_close()
    thread.join(timeout=2)
```

The pinned run returned 503 after the three-second metadata wait. Both profiles showed the startup goroutine in `[chan send]`, with `Host.NotifyComponentStatusChange` and `kubernetesprocessor.Start` in the same stack. OTLP had not started listening. The permission failure was visible in reflector logs, while the cache-timeout error did not reach the normal startup error return.

## Interpret readiness and choose the repair

The [service starts extensions before pipelines](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/service/service.go), so a working pprof HTTP server is compatible with blocked pipeline startup. The tested [health extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/extension/healthcheckextension/README.md) used its default legacy behavior; `extension.healthcheck.useComponentStatus` was disabled. Do not generalize these responses to every health implementation or gate setting.

Two additional local controls sent a synthetic log associated with a fake Pod UID:

| API behavior | Metadata waiting | Observed health | Log outcome |
| --- | --- | --- | --- |
| Denied | Enabled | 503 after timeout | Receiver did not start |
| Allowed initial synchronization | Enabled | 200 | Pod name added |
| Denied | Disabled | 200 | Log exported without pod name |

These were bounded localhost tests, not a real-cluster RBAC or rollout test. HTTP goroutine profiles provided the blocking evidence without a process-terminating diagnostic signal.

```mermaid
flowchart TD
    E[Metadata requests fail] --> F[Repair access or configuration]
    H[Startup remains blocked] --> P[Check repeated goroutine profiles]
    P --> M{Matches known fatal-status send?}
    M -->|Yes| V[Verify lifecycle fix in selected build]
    M -->|No| O[Investigate the observed blocking operation]
    F --> T[Retest startup and an enriched canary]
    V --> T
    O --> T
```

Repair the underlying API access problem and verify the lifecycle fix in the exact build you plan to deploy. An open proposal is not a released fix. Increasing the metadata timeout can accommodate measured slow synchronization, but cannot repair denied permissions or the blocked status send.

Disabling metadata waiting changes the startup requirement. Records processed before synchronization can leave without enrichment; the processor does not retroactively update exported records. Use that setting only when the resulting metadata gap is acceptable.

A [Kubernetes startup probe](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) gives initialization a finite budget. Repeated failure causes the kubelet to stop the container; restart follows the applicable restart policy. Liveness and readiness probing are delayed until the startup probe succeeds. Size that budget from observed healthy startup. Keep readiness meaningful, and verify an enriched canary after recovery: repeated restarts or a green health endpoint alone do not establish that the original failure is fixed.
