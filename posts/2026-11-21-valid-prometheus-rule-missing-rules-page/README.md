# How to Fix a Valid Prometheus Rule File That Does Not Appear on the `/rules` Page

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Monitoring, Kubernetes

Description: Trace a missing Prometheus rule from the selected server and loaded configuration through filesystem mounts, reloads, and Operator selection.

`promtool check rules` says the file is valid, yet the rule is missing from Prometheus. That result is possible because syntax checking does not install a rule. The file may be outside the configured glob, mounted into a different container, absent from a generated configuration, or waiting for a successful reload.

Treat this as a delivery investigation before rewriting PromQL. A loaded rule whose expression returns no series still belongs in the rule inventory. An expression with no matching data is a different problem from a definition that the server never loaded.

## Make sure you are inspecting the same server

Use a direct endpoint for one Prometheus replica while investigating. A load-balanced URL can send your configuration and rules requests to different replicas during a rollout. For Kubernetes, an approved port-forward to a specific Pod gives you a stable destination; use your actual namespace and Pod name:

```bash
kubectl -n monitoring port-forward pod/prometheus-main-0 9090:9090
```

Keep that command running in its terminal. In another terminal, inspect the loaded configuration and the complete rules response:

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:9090/api/v1/status/config |
  jq -r '.data.yaml'

curl --fail --silent --show-error \
  http://127.0.0.1:9090/api/v1/rules |
  jq '.data.groups[] | {file, name, rules: [.rules[].name]}'
```

These endpoints describe the running instance. The unfiltered rules request avoids confusing a UI filter with a missing definition. If the API includes the rule, investigate the browser filter, selected server, or reverse-proxy route rather than file loading. [Prometheus HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/).

## Follow the configured filename

For a directly managed Prometheus configuration, check `rule_files` in the runtime response:

```yaml
rule_files:
  - /etc/prometheus/rules/*.yml
```

The intended file must exist under that path in Prometheus's own filesystem. A host file called `availability.yaml` is not selected by this `.yml` glob. A container mount at `/rules` does not satisfy a path under `/etc/prometheus/rules`. Check the startup `--config.file` argument too: you may have changed a different main configuration from the one the process uses. [Configuration reference](https://prometheus.io/docs/prometheus/latest/configuration/configuration/).

When the Prometheus container contains `cat`, read the actual file rather than assuming a successful ConfigMap update changed it:

```bash
kubectl -n monitoring exec prometheus-main-0 -c prometheus -- \
  cat /etc/prometheus/rules/availability.yml
```

Replace the container name and path with the values in your Pod. If the image lacks diagnostic commands, use your platform's approved inspection mechanism; do not add privileges just to make this command work. Compare the file contents with the reviewed deployment artifact, including indentation and extension.

## Check ConfigMap projection details

A ConfigMap update and a file update inside a Pod are separate events. Kubernetes periodically refreshes ordinary ConfigMap volume projections, so an update can take time to appear. A ConfigMap mounted using `subPath` does **not** receive those updates. Inspect the Pod's `volumes` and `volumeMounts` rather than repeatedly asking Prometheus to reload an unchanged file. [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/).

For a stale `subPath` mount, update the workload through its normal rollout mechanism or change the mount design. For an ordinary projection, wait for the new contents and confirm them before triggering the reload. Also check whether the ConfigMap key was renamed without updating the volume's `items` mapping. A correct object in the Kubernetes API is not proof that the expected filename exists in the container.

## Validate and reload the deployed copy

Use a matching `promtool` release against the files actually delivered to the server:

```bash
promtool check rules /etc/prometheus/rules/availability.yml
promtool check config /etc/prometheus/prometheus.yml
```

The rule file needs the normal top-level `groups` structure. Passing a Kubernetes `PrometheusRule` resource directly to `check rules` is not equivalent to validating its `.spec` rule content. [Rule configuration](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).

Request a reload through the deployment's established mechanism. Prometheus supports `SIGHUP`, or a POST to `/-/reload` when lifecycle access is enabled. Check the response and logs, then repeat the rules API request. Do not infer success from file timestamps or a healthy process alone. [Management API](https://prometheus.io/docs/prometheus/latest/management_api/).

## If an Operator owns the configuration

With Prometheus Operator, inspect the `Prometheus` resource and its `ruleSelector` and `ruleNamespaceSelector`. A valid `PrometheusRule` can exist without being selected. Confirm resource labels, namespace labels, and the installed Operator's selector semantics. The Operator API distinguishes empty selectors from null selectors; do not assume every omitted field means every namespace. [Operator API reference](https://prometheus-operator.dev/docs/api-reference/api/).

Then inspect reconciliation logs and Events for rejected configuration resources. Repair the declarative input instead of editing generated rule files. The Operator's troubleshooting guide explains why API objects and generated Prometheus configuration are different checkpoints. [Operator troubleshooting](https://prometheus-operator.dev/docs/platform/troubleshooting/).

Once the definition appears in the rules API, continue with evaluation health and the expression's returned labels. That transition is useful evidence: deployment is now working, and any remaining problem is in evaluation or notification delivery.

## References

- [Prometheus runtime rules API](https://prometheus.io/docs/prometheus/latest/querying/api/)
- [Kubernetes ConfigMap volume updates](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Prometheus Operator selectors](https://prometheus-operator.dev/docs/api-reference/api/)
