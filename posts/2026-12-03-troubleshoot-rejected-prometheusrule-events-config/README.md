# Troubleshoot a Rejected PrometheusRule with Kubernetes Events and ConfigMaps

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Prometheus Operator, PrometheusRule, Kubernetes, Alerting, Observability

Description: Diagnose rejected PrometheusRule resources across admission webhooks, operator events and metrics, generated rulefiles ConfigMaps, and Prometheus reload failures.

You apply a `PrometheusRule` manifest to Kubernetes, `kubectl get prometheusrule` confirms the object exists, and you have already verified that your `Prometheus` resource's `ruleNamespaceSelector` and `ruleSelector` match it. Yet the alerts never show up on Prometheus's `/rules` page, or worse, an edit to an existing `PrometheusRule` makes previously working alerts vanish.

When a `PrometheusRule` is selected (or blocked before persistence) and **rejected**, the failure happens at one of three distinct layers: the validating admission webhook, the Prometheus Operator reconciliation loop, or Prometheus's own configuration reload. Each layer exposes different signals and carries a different blast radius.

This guide shows how to pinpoint which layer rejected your `PrometheusRule` and extract the exact root cause using Kubernetes Events, operator metrics and logs, the `StatusForConfigurationResources` status subresource, generated `rulefiles` ConfigMaps, and `promtool check rules`. All operator internals were verified directly against **Prometheus Operator `v0.95.2`** source code, and all `promtool` and live `/-/reload` behaviors were reproduced locally against **Prometheus `v3.16.0`** in Docker. Live-cluster `kubectl` commands shown below were not executed against a live Kubernetes cluster (local commands ran with `KUBECONFIG=/dev/null`).

> If your `PrometheusRule` is valid and simply never matched by `ruleNamespaceSelector`, `ruleSelector`, Helm defaults, or operator RBAC, start with [How to Make Prometheus Operator Select PrometheusRule Across Namespaces](https://oneuptime.com/blog/post/2026-12-03-prometheus-operator-select-rules-across-namespaces/view) before debugging rejections.

## The Three Rejection Layers and Their Blast Radius

A `PrometheusRule` travels through three validation boundaries on its way to active evaluation. Where it fails determines whether your old rules survive, disappear, or freeze on a stale revision.

```mermaid
flowchart TD
    A["kubectl apply PrometheusRule"] --> B{"Layer 1: CRD Schema and Admission Webhook"}
    B -->|"Rejected (HTTP 422)"| B1["Blocked before etcd; previous rules untouched"]
    B -->|"Allowed or Webhook Disabled"| C["Stored in etcd"]
    C --> D{"Layer 2: Operator Select, EnforceNamespaceLabel, ValidateRule"}
    D -->|"EnforceNamespaceLabel parse error"| D1["Silent drop: no Event, no log, no rejected metric"]
    D -->|"ValidateRule error or over 512 KiB"| D2["Event InvalidConfiguration, rejected gauge up, key omitted from ConfigMap"]
    D -->|"Valid"| E["Sync to prometheus-NAME-rulefiles-N ConfigMap"]
    E --> F["kubelet volume sync and config-reloader POST /-/reload"]
    F --> G{"Layer 3: Prometheus Rule Manager LoadGroups"}
    G -->|"Reload error (HTTP 500)"| G1["prometheus_config_last_reload_successful=0; old rule set restored, all updates stalled"]
    G -->|"HTTP 200 OK"| H["Rules active in /api/v1/rules"]
```

Understanding the blast radius at each layer prevents wrong assumptions during an incident:

| Layer | Component | What It Validates | Primary Signals | Blast Radius on Failure |
| :--- | :--- | :--- | :--- | :--- |
| Layer 1 | API Server and `prometheusrulevalidate` webhook | CRD schema plus `ValidateRule` (PromQL, templates, size) | Immediate `kubectl apply` HTTP `422` error | Safe: bad change never enters etcd; running rules stay intact |
| Layer 2 | Prometheus Operator (`Select` and `Sync`) | `EnforceNamespaceLabel`, version sanitization, `ValidateRule` (512 KiB max + `rulefmt.Parse`) | Warning Event `InvalidConfiguration`, `state="rejected"` gauge, `status.bindings`, operator `INFO`/`WARN` logs, missing ConfigMap key | High for that CR: the **entire** `PrometheusRule` file is omitted from `rulefiles` ConfigMaps, dropping even previously valid rules in that object |
| Layer 3 | `config-reloader` sidecar and Prometheus (`/-/reload`) | Live `rulefmt.ParseFile` against running Prometheus version and `--enable-feature` flags | `prometheus_config_last_reload_successful 0`, `reloader_last_reload_successful 0`, Prometheus `ERROR` logs, `POST /-/reload` HTTP `500` | Cluster-wide stall: Prometheus restores the previous rule set, blocking **all** rule updates across every `PrometheusRule` until fixed |

Use this triage flow to isolate the failing layer:

```mermaid
flowchart TD
    S0["Rule missing or stale in Prometheus"] --> S1{"Did kubectl apply succeed?"}
    S1 -->|"No (HTTP 422 / webhook error)"| L1["Debug Layer 1: Admission webhook scheme, promql-options, or manifest"]
    S1 -->|"Yes (object exists in etcd)"| S2{"Key NS-NAME-UID.yaml present in rulefiles ConfigMap?"}
    S2 -->|"No"| S3{"Check state=rejected gauge and kubectl describe Events"}
    S3 -->|"Rejected above 0 or InvalidConfiguration"| L2A["Debug Layer 2: Read operator INFO logs or run promtool on .spec"]
    S3 -->|"Rejected is 0 and no Event"| L2B["Check selectors/RBAC OR enforcedNamespaceLabel silent drop"]
    S2 -->|"Yes"| S4{"Is prometheus_config_last_reload_successful equal to 1?"}
    S4 -->|"0"| L3A["Debug Layer 3: Read Prometheus ERROR logs and check version/feature drift"]
    S4 -->|"1"| L3B["Check kubelet sync delay, config-reloader logs, and /api/v1/rules"]
```

## Layer 1: Validating Admission Webhook Rejections (and Why Broken Rules Slip Into etcd)

The `PrometheusRule` CRD's OpenAPI v3 schema ([`monitoring.coreos.com_prometheusrules.yaml` in v0.95.2](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/example/prometheus-operator-crd/monitoring.coreos.com_prometheusrules.yaml)) checks field types, duration regexes (`for`, `interval`, `query_offset`, `keep_firing_for`), and unique group names within a single CR (`x-kubernetes-list-map-keys: [name]`). It does **not** parse PromQL (`expr` is an `IntOrString`), validate Go templates in `annotations`, enforce `record` vs `alert` mutual exclusivity, or check the 512 KiB ConfigMap limit.

Semantic validation before etcd is handled by the validating admission webhook `prometheusrulevalidate.monitoring.coreos.com` at path `/admission-prometheusrules/validate` ([`pkg/admission/admission.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/admission/admission.go) and [`Documentation/platform/webhook.md`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/Documentation/platform/webhook.md)). When invoked, `validatePrometheusRules` runs the exact same `ValidateRule` function the controller uses and returns HTTP `422 Unprocessable Entity` (`StatusReasonInvalid`) with `"Rules are not valid"` and the full list of errors in `status.details.causes`. A companion mutating webhook (`prometheusrulemutate.monitoring.coreos.com`, path `/admission-prometheusrules/mutate`) coerces non-string label/annotation values to strings and attaches the annotation `prometheus-operator-validated: "true"`.

### Why Broken Rules Still Reach etcd

If `kubectl apply` accepted a rule with broken PromQL without complaining, check whether admission validation is actually enforced:

```bash
kubectl get validatingwebhookconfiguration -o custom-columns=NAME:.metadata.name,WEBHOOK:.webhooks[*].name,FAILURE:.webhooks[*].failurePolicy
```

Broken manifests slip into etcd for four common reasons:

1. **No `ValidatingWebhookConfiguration` installed:** Standalone Prometheus Operator deployments do not register admission webhooks automatically.
2. **Webhook disabled or set to fail open:** Charts such as `kube-prometheus-stack` allow disabling webhooks or configuring `failurePolicy: Ignore`. If the webhook Service is unreachable or its TLS `caBundle` is stale while `failurePolicy: Ignore` is set, the API server silently persists the unvalidated object.
3. **Namespace exclusions:** A `namespaceSelector` on the webhook (for example excluding namespaces labeled `excludeFromWebhook: "true"`) bypasses Layer 1 for those namespaces.
4. **No `prometheus-operator-validated` annotation:** Inspect `kubectl -n payments get prometheusrule payments-api-alerts -o jsonpath='{.metadata.annotations}'` if you also deploy the mutating webhook; absence of `prometheus-operator-validated: "true"` confirms the object bypassed admission.

### Reverse Trap: Webhook Rejecting Valid Prometheus 3.x Rules

Sometimes Layer 1 rejects a rule that Prometheus 3.x would gladly run. In Prometheus Operator `v0.95.2`, there is a default configuration mismatch between the admission webhook and the Prometheus controller:

- During reconciliation, the controller calls `ValidationSchemeForPrometheus(version)` ([`pkg/operator/validations.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/validations.go)), which enables **UTF-8 name validation** (`model.UTF8Validation`) for Prometheus `>= 3.0.0`, and maps `spec.enableFeatures` into PromQL `parser.Options` ([`pkg/prometheus/server/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go)).
- By contrast, the standalone `admission-webhook` binary ([`cmd/admission-webhook/main.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/admission-webhook/main.go)) defaults to `--name-validation-scheme=legacy` and `--promql-options=""`.
- Even more importantly, the operator's embedded admission handler ([`cmd/operator/main.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/operator/main.go)) hardcodes `model.LegacyValidation` and empty `parser.Options{}`.

If your teams author rules with UTF-8 metric or label names (such as `{"http.server.request.duration"}`) or experimental PromQL syntax, run the standalone `quay.io/prometheus-operator/admission-webhook:v0.95.2` Deployment with matching flags:

```yaml
args:
  - --web.enable-tls=true
  - --web.cert-file=/etc/tls/private/tls.crt
  - --web.key-file=/etc/tls/private/tls.key
  - --name-validation-scheme=utf8
  - --promql-options=experimental-functions,duration-expression-parsing,extended-range-selectors,binop-fill-modifiers
```

## Layer 2: Diagnosing Operator Reconciliation Rejections

Once a `PrometheusRule` is in etcd and selected by a `Prometheus` CR, `PrometheusRuleSelector.Select` ([`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go)) validates each resource before `PrometheusRuleSyncer.Sync` writes the generated ConfigMaps. Five diagnostic surfaces reveal what happened, and each has a subtle catch you should know about.

### 1. Check Operator Rejection Metrics

The Prometheus controller wraps its metrics registry with `controller="prometheus"` ([`pkg/prometheus/server/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/operator.go)) and reports rule counts using the CamelCase `PrometheusRuleKind` label value `resource="PrometheusRule"` ([`pkg/prometheus/server/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/prometheus/server/rules.go) and [`pkg/operator/operator.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/operator.go)):

```text
prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule",state="selected"}
prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule",state="rejected"}
```

Look closely at how `Select` computes those two gauges:

- `selected` is `len(prs.selection)`, which counts every matched `PrometheusRule` that passed `EnforceNamespaceLabel` (both valid and invalid).
- `rejected` is `len(prs.selection) - len(prs.ruleFiles)`.

Also note that a rejected `PrometheusRule` does **not** set `Prometheus.status.conditions[type=Reconciled]` to `False`. Likewise, `reason: NoSelectedResources` on the `Prometheus` CR only fires when **zero** resources are selected across all five configuration CRDs (`ServiceMonitor`, `PodMonitor`, `Probe`, `ScrapeConfig`, and `PrometheusRule`).

### 2. Inspect Kubernetes Events and Watch for Two Traps

When `generateRulesConfiguration` rejects a rule, the operator records a Kubernetes Warning Event on the `PrometheusRule` object with `Reason: InvalidConfiguration` and `Action: SelectingPrometheusRuleResources`:

```bash
kubectl -n payments describe prometheusrule payments-api-alerts
kubectl -n payments get events --field-selector involvedObject.kind=PrometheusRule,involvedObject.name=payments-api-alerts --sort-by='.lastTimestamp'
```

You will see an event resembling:

```text
Type     Reason                Age   From                   Message
----     ------                ----  ----                   -------
Warning  InvalidConfiguration  2m    prometheus-controller  PrometheusRule payments-api-alerts was rejected due to invalid configuration: invalid rule
```

Notice two critical traps verified in `v0.95.2`:

1. **The Event message only says `invalid rule`.** Inside `generateRulesConfiguration` ([`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go)), the operator logs each detailed validation error at **`INFO`** level (`msg="invalid rule" err="..."`) and then returns a generic `errors.New("invalid rule")`. That generic string is what flows into the Event, the `WARN` log (`msg="skipping prometheusrule" error="invalid rule"`), and `status.bindings`.
2. **Events may be silently disabled by RBAC.** At startup ([`cmd/operator/main.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/operator/main.go)), the operator runs a cluster-scoped `SelfSubjectAccessReview` checking `create` and `patch` on `events.k8s.io/events`. If denied, it logs `missing permission to emit events` and disables Event creation while continuing to run. Always verify:

```bash
kubectl auth can-i create events.events.k8s.io --all-namespaces \
  --as=system:serviceaccount:monitoring:prometheus-operator
kubectl auth can-i patch events.events.k8s.io --all-namespaces \
  --as=system:serviceaccount:monitoring:prometheus-operator
```

### 3. Read Operator `INFO` Logs (Not Just `WARN` or `ERROR`)

Because detailed `ValidateRule` errors are emitted at `INFO` level immediately before the `WARN` line, filter the operator logs around your rule name:

```bash
kubectl -n monitoring logs deploy/prometheus-operator | grep -E 'payments-api-alerts|invalid rule|skipping prometheusrule'
```

If your operator runs with `--log-level=warn` or `--log-level=error`, those `INFO` lines are suppressed completely, leaving only `error="invalid rule"`. In that case, extract `.spec` and run `promtool check rules` locally (shown below) rather than restarting the operator just to lower log verbosity.

### 4. Enable `StatusForConfigurationResources` for Per-Rule `status.bindings`

In Prometheus Operator `v0.95.2`, the `StatusForConfigurationResources` feature gate ([`pkg/operator/feature_gates.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/feature_gates.go), disabled by default in [`pkg/operator/config.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config.go)) writes binding status directly onto each selected `PrometheusRule`. Enable it with:

```text
--feature-gates=StatusForConfigurationResources=true
```

Before turning it on, ensure the operator's ServiceAccount has `update` and `patch` RBAC on `prometheusrules/status`, `servicemonitors/status`, `podmonitors/status`, and `probes/status` (plus `alertmanagerconfigs/status` if the Alertmanager controller is active). At startup, `cmd/operator/main.go` checks `update` permissions on those status subresources and exits with code `1` if any are missing, while `pkg/operator/config_resource.go` uses `patch` at runtime whenever updating or removing an existing binding.

Once enabled, every bound `PrometheusRule` exposes `status.bindings` ([`pkg/operator/config_resource.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/config_resource.go)):

```bash
kubectl -n payments get prometheusrule payments-api-alerts -o jsonpath='{.status.bindings}' | jq .
```

```json
[
  {
    "group": "monitoring.coreos.com",
    "resource": "prometheuses",
    "namespace": "monitoring",
    "name": "main",
    "conditions": [
      {
        "type": "Accepted",
        "status": "False",
        "reason": "InvalidConfiguration",
        "message": "invalid rule",
        "observedGeneration": 4,
        "lastTransitionTime": "2026-12-03T14:20:00Z"
      }
    ]
  }
]
```

Check `observedGeneration` against `.metadata.generation`: if they differ, reconciliation has not processed your latest edit yet. Also confirm the operator's feature gate gauge `prometheus_operator_feature_gate{name="StatusForConfigurationResources"}` is `1`.

### 5. Inspect the Generated `prometheus-<name>-rulefiles-<n>` ConfigMaps

Prometheus Operator packs accepted rules into sharded ConfigMaps inside the **Prometheus instance's namespace** named `prometheus-<prometheus-name>-rulefiles-0`, `-1`, and so on, labeled with `prometheus-name: <prometheus-name>`. Each accepted `PrometheusRule` becomes a key named `<namespace>-<name>-<uid>.yaml` ([`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go)).

List the shards and search for your rule's key:

```bash
RULE_UID=$(kubectl -n payments get prometheusrule payments-api-alerts -o jsonpath='{.metadata.uid}')
echo "Expected key: payments-payments-api-alerts-${RULE_UID}.yaml"

for cm in $(kubectl -n monitoring get configmap -l prometheus-name=main -o jsonpath='{.items[*].metadata.name}'); do
  echo "=== $cm ==="
  kubectl -n monitoring get configmap "$cm" -o json | jq -r '.data // {} | keys[]'
done | grep -E '^===|payments-payments-api-alerts'
```

If the key is **absent**, Layer 2 rejected or skipped the rule. Remember the blast radius: if `payments-api-alerts` was previously valid and your latest update broke one rule inside it, `PrometheusRuleSyncer.Sync` overwrites the ConfigMap **without** that key, dropping every rule in that `PrometheusRule` from Prometheus.

If the key **is present**, inspect the exact YAML the operator serialized (including any `enforcedNamespaceLabel` rewrites or version-sanitized fields):

```bash
kubectl -n monitoring get configmap prometheus-main-rulefiles-0 \
  -o json | jq -r --arg k "payments-payments-api-alerts-${RULE_UID}.yaml" '.data[$k]'
```

### Summary of Layer 2 Rejection Causes

| Failure Mode | `state="rejected"` Increments? | `InvalidConfiguration` Event? | Key in `rulefiles` ConfigMap? | Root Cause and Fix |
| :--- | :--- | :--- | :--- | :--- |
| Invalid PromQL, Go template, recording rule with `for`/`annotations`, invalid label/metric name | Yes | Yes (unless `events.k8s.io` RBAC missing) | No (omitted) | Read operator `INFO` log (`msg="invalid rule"`) or run `promtool check rules` on `.spec`. |
| Serialized rule YAML exceeds `MaxConfigMapDataSize` (`524288` bytes / 512 KiB) | Yes | Yes | No (omitted) | Split the large `PrometheusRule` into multiple smaller `PrometheusRule` CRs. Each single file must fit within 512 KiB (`0.5 * corev1.MaxSecretSize`). |
| `enforcedNamespaceLabel` active and `ParseExpr` fails (bad PromQL **or** experimental PromQL function) | **No** | **No** | No (omitted) | In `v0.95.2`, `EnforceNamespaceLabel` ([`pkg/namespacelabeler/labeler.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/namespacelabeler/labeler.go)) parses `expr` with empty `parser.Options{}` (ignoring `spec.enableFeatures`) and `Select` hits `continue` silently. Fix PromQL or add the CR to `spec.excludedFromEnforcement`. |
| Operator strips fields via `sanitizePrometheusRulesSpec` | No | No | Yes (modified) | Operator logs `WARN` (`ignoring 'keep_firing_for'`, ``ignoring `query_offset` ``, ``ignoring `limit` ``, `ignoring group labels`) and removes fields unsupported by `spec.version`. Set `spec.version` to match your Prometheus image. |

## Extract `.spec` and Run `promtool check rules` Locally

Because Layer 2 Events and `status.bindings` condense every validation failure into `"invalid rule"`, extracting `.spec` and running `promtool check rules` (from the exact same Prometheus version your cluster runs) is the fastest way to see every error with line numbers.

On a live cluster, `kubectl ... -o json | jq '.spec'` outputs JSON (which is valid YAML 1.2 for `promtool`) and pipes directly into `promtool check rules` on standard input, requiring no `yq` installation:

```bash
kubectl -n payments get prometheusrule payments-api-alerts -o json \
  | jq '.spec' \
  | promtool check rules
```

For an offline `PrometheusRule` YAML file (in Git or CI), extract `spec:` with `yq '.spec' payments-api-alerts.yaml` or standard-library Python 3, check its byte count against the `524288`-byte `MaxConfigMapDataSize` cap, and run `promtool check rules`:

```bash
# Verified locally with Python 3 and prom/prometheus:v3.16.0
python3 -c '
import sys, textwrap
lines = open(sys.argv[1]).read().splitlines()
in_spec, buf = False, []
for line in lines:
    if not in_spec:
        if line.rstrip() == "spec:":
            in_spec = True
        continue
    if line and not line[0].isspace():
        break
    buf.append(line)
print(textwrap.dedent("\n".join(buf)))
' payments-api-alerts.yaml > extracted-spec.yaml

wc -c extracted-spec.yaml
promtool check rules extracted-spec.yaml
```

Against a fixture containing a missing `]` in PromQL, an unclosed Go template in `annotations.summary`, and a `for: 5m` field on a recording rule, `prom/prometheus:v3.16.0` pinpoints all three errors:

```text
Checking extracted-spec.yaml
  FAILED:
extracted-spec.yaml: 5:15: group "payments-api", rule 1, "PaymentsHighErrorRate": could not parse expression: 1:62: parse error: unexpected ")" in subquery or range, expected ":" or "]"
extracted-spec.yaml: group "payments-api", rule 2, "PaymentsLatencyHigh": annotation "summary": template: __alert_PaymentsLatencyHigh:1: unclosed action
extracted-spec.yaml: 14:17: group "payments-api", rule 3, "job:payments_errors:rate5m": invalid field 'for' in recording rule
```

Two additional `promtool` checks catch errors that frequently surprise teams:

1. **Experimental PromQL feature flags:** A rule using `mad_over_time(...)` fails default validation until you pass `--enable-feature=promql-experimental-functions` (matching `spec.enableFeatures` on the `Prometheus` CR):

```text
# Without --enable-feature=promql-experimental-functions (exit code 1):
extracted-exp.yaml: 5:15: group "payments-anomalies", rule 1, "PaymentsLatencyOutlier": could not parse expression: 1:1: parse error: function "mad_over_time" is not enabled

# With --enable-feature=promql-experimental-functions (exit code 0):
Checking extracted-exp.yaml
  SUCCESS: 1 rules found
```

2. **Duplicate rules lint:** Prometheus `rulefmt.Parse` allows duplicate rules inside a group, but `promtool check rules --lint-fatal` (where `--lint="duplicate-rules"` is enabled by default) catches them with exit code `3`:

```text
Checking extracted-dup.yaml
  FAILED:
lint error 1 duplicate rule(s) found.
Metric: PaymentsHighErrorRate
Label(s):
Might cause inconsistency while recording expressions
```

For building a full CI gate around `promtool check rules`, see [How to Validate Prometheus Rule YAML and PromQL with `promtool check rules`](https://oneuptime.com/blog/post/2026-11-21-validate-prometheus-rule-yaml-promql-promtool/view).

## Layer 3: Config-Reloader and Prometheus Reload Rejections

Suppose your `<namespace>-<name>-<uid>.yaml` key **is** inside `prometheus-<name>-rulefiles-<n>`, yet the new or updated rules still do not appear in Prometheus. Now the problem is in the Pod delivery and reload loop.

```mermaid
sequenceDiagram
    participant Op as Prometheus Operator
    participant CM as rulefiles ConfigMap
    participant Kube as kubelet Volume Sync
    participant Rel as config-reloader Sidecar
    participant Prom as Prometheus Server

    Op->>CM: Update prometheus-main-rulefiles-0
    CM-->>Kube: Periodic projection sync (up to ~60s)
    Kube->>Rel: Files updated under /etc/prometheus/rules/
    Rel->>Prom: POST http://localhost:9090/-/reload (after 1s delay)
    alt Rule invalid for running Prometheus version or flags
        Prom-->>Rel: HTTP 500 Internal Server Error
        Note over Prom: Logs loading groups failed; restores previous rule set; sets prometheus_config_last_reload_successful=0
        Rel->>Prom: Retry every 5s (reloader_last_reload_successful=0)
    else Rule valid
        Prom-->>Rel: HTTP 200 OK
        Note over Prom: Loads new rule groups; sets prometheus_config_last_reload_successful=1
    end
```

### How a Rule Passes Layer 2 and Still Fails Layer 3

Because the operator runs `ValidateRule` before writing the ConfigMap, Layer 3 rejections usually stem from **mismatch or drift** between what the operator validated and what the Prometheus binary actually accepts:

1. **`spec.image` vs `spec.version` drift:** In `v0.95.2`, `spec.version` defaults to `v3.14.0` ([`pkg/operator/defaults.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/defaults.go)). If you pin an older Prometheus container via `spec.image` without updating `spec.version`, `sanitizePrometheusRulesSpec` ([`pkg/operator/rules.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/operator/rules.go)) assumes you are running `v3.14.0` and leaves newer fields in the generated ConfigMap:

| `PrometheusRule` Field / Feature | Minimum Prometheus Version | What Operator Does If `spec.version` Is Accurate | Layer 3 Failure If `spec.image` Is Older Than `spec.version` |
| :--- | :--- | :--- | :--- |
| `groups[].limit` | `v2.31.0` | Strips `limit` with `WARN` log | Unknown field `limit` on reload |
| `rules[].keep_firing_for` | `v2.42.0` | Strips `keep_firing_for` with `WARN` log | Unknown field `keep_firing_for` on reload (see [Use `for` and `keep_firing_for` to Prevent Flapping Prometheus Alerts](https://oneuptime.com/blog/post/2026-12-03-prometheus-for-keep-firing-for-alerts/view)) |
| `groups[].query_offset` | `v2.53.0` | Strips `query_offset` with `WARN` log | Unknown field `query_offset` on reload |
| `groups[].labels` | `v3.0.0` | Strips group `labels` with `WARN` log | Unknown field `labels` on reload |
| UTF-8 metric and label names | `v3.0.0` | Uses `LegacyValidation` below `3.0.0` | Invalid metric/label name on Prometheus `2.x` |
| `groups[].partial_response_strategy` | Thanos Ruler only | Always stripped for Prometheus | Unknown field if injected outside operator |

2. **PromQL feature flag mismatch:** If a rule file uses an experimental PromQL function (such as `mad_over_time`) or syntax that is not enabled on the running Prometheus server's `--enable-feature` flags (or is mounted from a manual ConfigMap edit), Prometheus rejects the reload.
3. **Unrelated `prometheus.yaml` error:** A broken `additionalScrapeConfigs` or relabel rule in the main configuration aborts the same `/-/reload` call, freezing rule updates as a side effect.
4. **`config-reloader` transport or timing issue:** In [`cmd/prometheus-config-reloader/main.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/cmd/prometheus-config-reloader/main.go), the sidecar watches `/etc/prometheus/rules/prometheus-<name>-rulefiles-<n>` (`watch-interval` default `3m`, `delay-interval` `1s`, `retry-interval` `5s`, `reload-timeout` `30s`). Wait for kubelet's periodic ConfigMap projection (~60 seconds by default) before assuming reload broke, and inspect `config-reloader` logs for TLS, timeout, or connection-refused errors.

### Live Reproduction: Layer 3 Reload Rejection in Prometheus `v3.16.0`

To observe exact Layer 3 behavior, we ran Prometheus `v3.16.0` locally in Docker with `--web.enable-lifecycle` and an operator-style rule directory `/etc/prometheus/rules/prometheus-main-rulefiles-0/*.yaml` containing one valid rule (`PaymentsHighErrorRate`).

When a second file (`payments-payments-anomaly-alerts-22222222.yaml`) using `mad_over_time(...)` is written without `--enable-feature=promql-experimental-functions`, calling `POST /-/reload` returns HTTP `500`:

```text
HTTP/1.1 500 Internal Server Error
Content-Type: text/plain; charset=utf-8

failed to reload config: one or more errors occurred while applying the new configuration (--config.file="/etc/prometheus/prometheus.yml")
```

Prometheus logs the exact file, line, group, and rule error, then explicitly restores the previous rule set ([`rules/manager.go` in Prometheus v3.16.0](https://github.com/prometheus/prometheus/blob/v3.16.0/rules/manager.go)):

```text
time=2026-12-03T14:49:37.260Z level=ERROR source=manager.go:286 msg="loading groups failed" component="rule manager" err="/etc/prometheus/rules/prometheus-main-rulefiles-0/payments-payments-anomaly-alerts-22222222.yaml: 5:15: group \"payments-anomalies\", rule 1, \"PaymentsLatencyOutlier\": could not parse expression: 1:1: parse error: function \"mad_over_time\" is not enabled"
time=2026-12-03T14:49:37.331Z level=ERROR source=main.go:1772 msg="Failed to apply configuration" err="error loading rules, previous rule set restored"
time=2026-12-03T14:49:37.331Z level=ERROR source=main.go:1442 msg="Error reloading config" err="one or more errors occurred while applying the new configuration (--config.file=\"/etc/prometheus/prometheus.yml\")"
```

An unknown field (the same error class caused by `spec.image` vs `spec.version` drift) produces a YAML unmarshal error with the exact line number:

```text
time=2026-12-03T14:49:52.203Z level=ERROR source=manager.go:286 msg="loading groups failed" component="rule manager" err="/etc/prometheus/rules/prometheus-main-rulefiles-0/payments-payments-anomaly-alerts-22222222.yaml: yaml: unmarshal errors:\n  line 3: field partial_response_strategy not found in type rulefmt.RuleGroup"
time=2026-12-03T14:49:52.407Z level=ERROR source=main.go:1772 msg="Failed to apply configuration" err="error loading rules, previous rule set restored"
```

Meanwhile, Prometheus flips `prometheus_config_last_reload_successful` to `0` while `/api/v1/rules` continues serving the last known good rule (`PaymentsHighErrorRate`):

```text
prometheus_config_last_reload_success_timestamp_seconds 1.7963093233009503e+09
prometheus_config_last_reload_successful 0
```

```json
{
  "file": "/etc/prometheus/rules/prometheus-main-rulefiles-0/payments-payments-api-alerts-11111111.yaml",
  "name": "payments-api",
  "rules": [
    "PaymentsHighErrorRate"
  ]
}
```

Once the offending expression is replaced with supported `stddev_over_time(...)` and `POST /-/reload` runs again, Prometheus returns `HTTP/1.1 200 OK`, flips `prometheus_config_last_reload_successful` back to `1`, and loads both rule groups:

```text
prometheus_config_last_reload_successful 1
prometheus_rule_group_rules{rule_group="/etc/prometheus/rules/prometheus-main-rulefiles-0/payments-payments-anomaly-alerts-22222222.yaml;payments-anomalies"} 1
prometheus_rule_group_rules{rule_group="/etc/prometheus/rules/prometheus-main-rulefiles-0/payments-payments-api-alerts-11111111.yaml;payments-api"} 1
```

### Live-Cluster Commands to Verify Layer 3

Inspect both the `config-reloader` and `prometheus` containers on a specific replica, then query Prometheus's runtime metrics and `/api/v1/rules`:

```bash
# 1. Check config-reloader and Prometheus container logs
kubectl -n monitoring logs prometheus-main-0 -c config-reloader --tail=50
kubectl -n monitoring logs prometheus-main-0 -c prometheus --tail=100 | grep -iE 'loading groups failed|previous rule set restored|error reloading config'

# 2. Verify the mounted file inside the Prometheus container
kubectl -n monitoring exec prometheus-main-0 -c prometheus -- \
  ls -la /etc/prometheus/rules/prometheus-main-rulefiles-0/

# 3. Port-forward to the specific replica and inspect reload status plus active rules
kubectl -n monitoring port-forward pod/prometheus-main-0 9090:9090
```

In a second terminal:

```bash
curl -sf http://127.0.0.1:9090/metrics | grep -E '^prometheus_config_last_reload_successful |^prometheus_rule_group_rules'
curl -sf http://127.0.0.1:9090/api/v1/rules | jq '.data.groups[] | {file, name, rules: [.rules[] | {name, type, health}]}'
```

Also watch the sidecar metrics exposed by `prometheus-config-reloader` (powered by `thanos/pkg/reloader` `v0.42.5`): `reloader_last_reload_successful`, `reloader_reloads_total`, and `reloader_reloads_failed_total`.

## Catch Rejected Rules Automatically with Meta-Alerts and OneUptime

Waiting until a real outage reveals that an alerting rule was silently rejected is avoidable. Add two meta-alerts in a dedicated, well-tested platform `PrometheusRule` so your on-call team knows within minutes when either Layer 2 or Layer 3 rejects a change:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: prometheus-rule-pipeline-health
  namespace: monitoring
  labels:
    prometheus-rule: "enabled"
spec:
  groups:
    - name: prometheus-rule-pipeline
      rules:
        - alert: PrometheusOperatorRejectedRules
          expr: prometheus_operator_managed_resources{controller="prometheus",resource="PrometheusRule",state="rejected"} > 0
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Prometheus Operator rejected {{ $value }} PrometheusRule resource(s)"
            description: "Check operator INFO logs and Warning Events (Reason=InvalidConfiguration) for rejected PrometheusRule objects."
        - alert: PrometheusConfigReloadFailed
          expr: prometheus_config_last_reload_successful == 0
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Prometheus {{ $labels.pod }} failed to reload configuration or rules"
            description: "Prometheus restored its previous rule set and is blocking new rule updates. Inspect prometheus and config-reloader logs."
```

To ensure these pipeline failures actually wake someone up and track resolution cleanly, route Alertmanager notifications to a **OneUptime Incoming Request** monitor ([OneUptime Prometheus Alertmanager integration docs](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager)):

```yaml
route:
  receiver: oneuptime
  group_by: ["alertname", "namespace", "pod"]

receivers:
  - name: oneuptime
    webhook_configs:
      - url: "https://oneuptime.com/heartbeat/<secret-key>"
        send_resolved: true
```

Grouping incidents in OneUptime by `requestBody.alerts[*].fingerprint` with `send_resolved: true` opens a dedicated incident as soon as a broken `PrometheusRule` is rejected or stalls a reload, and resolves it automatically once the corrected manifest reconciles and reloads cleanly.

## Summary

1. **Pinpoint the layer first:** HTTP `422` on `kubectl apply` is Layer 1 (admission webhook); a missing `<namespace>-<name>-<uid>.yaml` key in `prometheus-<name>-rulefiles-<n>` is Layer 2 (operator reconciliation); a present key with `prometheus_config_last_reload_successful 0` is Layer 3 (`config-reloader` and Prometheus `/-/reload`).
2. **Look past `"invalid rule"`:** In Prometheus Operator `v0.95.2`, Events (`InvalidConfiguration`), `WARN` logs, and `status.bindings` all report only `"invalid rule"`. Check operator `INFO` logs or pipe `kubectl get prometheusrule ... -o json | jq '.spec' | promtool check rules` for exact line numbers.
3. **Watch the silent traps:** Missing cluster-wide `events.k8s.io` RBAC disables Events; `enforcedNamespaceLabel` silently skips unparseable or experimental-PromQL rules without incrementing `state="rejected"`; and a Layer 2 rejection on an updated rule removes its entire file from the ConfigMap.
4. **Align versions, flags, and meta-alerts:** Match `spec.version` to `spec.image`, align standalone `admission-webhook` flags with Prometheus `spec.enableFeatures`, and alert on both `state="rejected"` and `prometheus_config_last_reload_successful == 0`.

*Verification note: `.spec` extraction, `promtool check rules` checks (`--enable-feature=promql-experimental-functions`, `--lint-fatal`), and live `/-/reload` rejection and recovery were reproduced locally in Docker using `prom/prometheus:v3.16.0` with `KUBECONFIG=/dev/null`. Prometheus Operator behavior was verified directly against pinned `v0.95.2` source code; cluster `kubectl` commands were not executed against a live Kubernetes cluster.*
