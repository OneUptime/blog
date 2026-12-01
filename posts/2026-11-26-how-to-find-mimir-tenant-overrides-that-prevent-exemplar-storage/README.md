# How to Find Mimir Tenant Overrides That Prevent Exemplar Storage

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Mimir, Prometheus, Exemplars, Troubleshooting

Description: Inspect Mimir's effective tenant limits and loaded runtime configuration to find overrides that disable exemplar storage, then verify recovery.

Your application emits exemplars, Prometheus forwards them, and ordinary metrics reach Mimir. Yet one tenant has no exemplar results. Before changing Grafana, inspect that tenant's effective `max_global_exemplars_per_user` value.

In Mimir, zero disables exemplar ingestion. A positive value in the main configuration does not guarantee a positive tenant limit: a runtime override can replace it. The [configuration reference](https://grafana.com/docs/mimir/latest/configure/configuration-parameters/#limits) documents this setting as a cluster-wide, per-tenant in-memory capacity, with a default of zero.

The commands below target the Mimir 3.2 configuration and API behavior. Replace example endpoints, tenant IDs, selectors, and timestamps with values from your deployment.

## Establish the tenant and the incoming evidence

Identify the tenant Mimir actually receives after authentication or gateway routing. Use the same tenant for the verification query. A tenant name inferred from an application label can differ from the `X-Scope-OrgID` attached to remote write.

Keep one recent exemplar's trace ID, metric labels, and timestamp. Confirm it appears upstream and that your sender forwards exemplars. For a Prometheus server, Grafana's [prerequisite checklist](https://grafana.com/docs/mimir/latest/manage/use-exemplars/before-you-begin/) includes exemplar storage and `send_exemplars: true` on the applicable remote-write destination. Successful ordinary sample delivery alone is insufficient evidence.

## Read the effective value on a running component

Connect to an individual Mimir component's HTTP listener through your administrative connection. For example, the following assumes a local port-forward already exposes an ingester on port 18080; include any configured server path prefix in the URL. Add the authentication your deployment requires.

```bash
MIMIR_ADMIN='http://127.0.0.1:18080'
MIMIR_TENANT='checkout-prod'

curl --fail --silent --show-error \
  -H "X-Scope-OrgID: ${MIMIR_TENANT}" \
  "${MIMIR_ADMIN}/api/v1/user_limits" \
  | jq '{max_global_exemplars_per_user}'
```

The [tenant-limits handler in Mimir 3.2.0](https://github.com/grafana/mimir/blob/mimir-3.2.0/pkg/util/validation/user_limits_handler.go) includes this exact JSON field and falls back to the default limits when the tenant has no override.

An illustrative failure response is:

```json
{"max_global_exemplars_per_user": 0}
```

Repeat against the relevant ingesters and distributors. A response from one replica establishes what that process loaded; it does not establish consistency across the deployment.

The [HTTP API documentation](https://grafana.com/docs/mimir/latest/references/http-api/#get-tenant-limits) notes that this endpoint requires runtime configuration to be enabled. A gateway 404 or a process without runtime configuration does not mean the limit is zero. Check the component directly and inspect its startup configuration.

## Locate the setting that wins

Capture both configuration layers from the same process:

```bash
curl --fail --silent --show-error \
  "${MIMIR_ADMIN}/config" > mimir-startup.yaml
curl --fail --silent --show-error \
  "${MIMIR_ADMIN}/runtime_config" > mimir-runtime.yaml
```

`/config` includes startup defaults and CLI settings but excludes tenant overrides. `/runtime_config` shows the loaded runtime configuration. These are distinct views in the [Mimir HTTP API](https://grafana.com/docs/mimir/latest/references/http-api/#configuration).

For example, the relevant startup fragment might be:

```yaml
limits:
  max_global_exemplars_per_user: 100000
runtime_config:
  file: /etc/mimir/runtime.yaml
```

But the runtime configuration might contain:

```yaml
overrides:
  checkout-prod:
    max_global_exemplars_per_user: 0
```

That zero explains the tenant-specific failure. Increasing the startup limit again will not remove it.

Trace `runtime_config.file` back to the deployed configuration source. If multiple files are configured, inspect their order: Mimir merges them from left to right. A later file can restore the unwanted value. Runtime values take precedence over startup settings; unspecified tenant limits inherit the defaults. These precedence rules are documented in [runtime configuration](https://grafana.com/docs/mimir/latest/configure/about-runtime-configuration/).

On Kubernetes, compare the mounted files and runtime responses across pods. An updated configuration source with unchanged process output points to propagation, mounting, or reload trouble. Inspect component logs for parsing or loading failures before assuming the edit took effect.

## Correct the override and prove it loaded

Either remove the exemplar override so the tenant inherits the intended default, or set an explicit capacity in the runtime file. Preserve the tenant's other limits. This is a fragment to merge into the existing configuration:

```yaml
overrides:
  checkout-prod:
    max_global_exemplars_per_user: 100000
```

Deploy the change through the configuration source that owns the file. Runtime changes reload periodically, while changing the global startup configuration requires a rollout. Grafana documents both paths in [storing exemplars](https://grafana.com/docs/mimir/latest/manage/use-exemplars/store-exemplars/). Re-read the effective value on every relevant replica after the configured reload interval.

## Verify with a fresh exemplar

Generate a new request whose exemplar is visible upstream, then query Mimir promptly. The following assumes the default `/prometheus` query prefix and a locally forwarded query-frontend on port 18081:

```bash
curl --fail --silent --show-error --get \
  'http://127.0.0.1:18081/prometheus/api/v1/query_exemplars' \
  -H "X-Scope-OrgID: ${MIMIR_TENANT}" \
  --data-urlencode 'query=http_request_duration_seconds_bucket{job="checkout"}' \
  --data-urlencode 'start=2026-11-26T10:00:00Z' \
  --data-urlencode 'end=2026-11-26T10:05:00Z'
```

Replace the time window with the new request's actual time. Check for its trace ID in the returned exemplars, rather than treating an HTTP success as proof of storage.

Mimir uses a bounded [exemplar circular buffer](https://grafana.com/docs/mimir/latest/manage/use-exemplars/about-exemplars/), so an old missing exemplar can also reflect eviction. A fresh exemplar that reaches the API confirms storage recovery. If it still does not appear, investigate sender forwarding and ingestion rejection next; if it appears but Grafana has no marker, investigate the query and visualization settings.
