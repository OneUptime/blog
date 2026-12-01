# How to Disable Exemplar Queries in Provisioned Grafana Panels for Unsupported Prometheus Proxies

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana, Prometheus, Exemplars, Troubleshooting, Observability

Description: Disable per-query exemplar requests in provisioned Grafana dashboards while preserving ordinary Prometheus queries and recognizing capability probes.

A dashboard can display healthy graphs while Grafana repeatedly logs `Exemplar query failed`. One explanation is that a Prometheus-compatible proxy supports ordinary queries but does not implement the exemplar endpoint. Imported dashboards can carry enabled exemplar settings even when nobody configured trace links.

The durable fix is to disable exemplars on the affected query targets in the dashboard source. The examples below use Grafana's Classic dashboard JSON structure. They are checked against Grafana 12.3.0 source; dashboards exported in the newer V2 resource format have a different structure and need an equivalent change in their query definitions.

## Confirm which request fails

Look for the request path, data source, and query expression in Grafana or proxy logs. Prometheus exposes exemplar retrieval through a separate `/api/v1/query_exemplars` endpoint, with a query and time range. Successful `/api/v1/query_range` requests therefore do not establish exemplar support. See the [Prometheus HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/#querying-exemplars).

Compare requests through the same proxy route and credentials Grafana uses. A 404 can mean a missing proxy route; a 401 or 403 calls for an authentication or authorization investigation. An empty successful exemplar result means something different from an unsupported endpoint.

Grafana 12.3.0 deliberately logs exemplar failures while continuing to process ordinary query results, explaining why the panel may still look healthy. That behavior is visible in its [backend query execution](https://github.com/grafana/grafana/blob/v12.3.0/pkg/promlib/querydata/request.go).

## Set the target's exemplar flag

In the panel editor, expand each affected Prometheus query's options and turn **Exemplars** off. Grafana documents this as a query option; instant queries do not support exemplars. Keep the existing query type appropriate for the visualization. See the [query editor documentation](https://grafana.com/docs/grafana/latest/datasources/prometheus/query-editor/#exemplars).

In Classic JSON, the corresponding property is the singular boolean `exemplar` inside each target:

```json
{
  "type": "timeseries",
  "title": "Target availability",
  "datasource": {
    "type": "prometheus",
    "uid": "metrics-proxy"
  },
  "targets": [
    {
      "refId": "A",
      "expr": "up",
      "range": true,
      "instant": false,
      "exemplar": false
    }
  ]
}
```

This is a panel fragment, not a complete dashboard. Replace `metrics-proxy` with the actual data source UID. The [Prometheus query model](https://github.com/grafana/grafana/blob/v12.3.0/packages/grafana-prometheus/src/dataquery.ts) defines `exemplar` as a boolean. Use JSON `false`, not the string `"false"`.

Removing `exemplarTraceIdDestinations` from data source provisioning changes trace-link configuration. It does not replace the target setting: those destinations define where exemplar links lead, as described in the [data source configuration documentation](https://grafana.com/docs/grafana/latest/datasources/prometheus/configure/#exemplars).

## Patch the provisioned source

A UI experiment is useful for diagnosis, but save the change in Git, Jsonnet, Helm templates, or whichever source produces the deployed dashboard. Grafana does not write UI edits back into provisioning files. Later provisioning updates overwrite database changes, even when `allowUiUpdates` permits saving through the UI. See [provisioned dashboard changes](https://grafana.com/docs/grafana/latest/administration/provisioning/#make-changes-to-a-provisioned-dashboard).

For Classic JSON using object-form data source references, this `jq` filter creates a reviewable output file. It matches the effective target data source UID, falling back to the panel's data source, and traverses nested rows:

```bash
jq --arg uid 'metrics-proxy' '
  def source_uid:
    if type == "object" then .uid else null end;
  walk(
    if type == "object" and (.targets? | type == "array") then
      . as $panel
      | .targets |= map(
          if ((.datasource // $panel.datasource) | source_uid) == $uid
          then .exemplar = false
          else .
          end
        )
    else .
    end
  )
' dashboard.json > dashboard.patched.json

diff -u dashboard.json dashboard.patched.json
```

Review formatting changes separately from the added flags, then transfer the patch into the authoritative source and regenerate. Resolve data source variables and legacy name-string references before using this UID-based filter. For mixed panels, check each target's reference. For library panels, update the managed library-panel definition as well.

## Verify after provisioning reloads

Reload the dashboard after your deployment has delivered the updated file and Grafana has processed it. Confirm the deployed JSON contains `exemplar: false` for every affected target, including targets inside collapsed rows.

Refresh the panel several times. Inspect Grafana's query request payload and proxy logs together: the metric queries should continue, while exemplar requests containing those panel expressions should stop. Check other dashboard copies and open Explore sessions if refresh-driven failures remain.

There is one important limit: Grafana 12.3.0 also probes exemplar availability during data source initialization using the expression `test`. That probe is separate from panel targets, so this change does not guarantee zero requests to the endpoint. Both the initialization probe and the target flag check appear in the [versioned data source implementation](https://github.com/grafana/grafana/blob/v12.3.0/packages/grafana-prometheus/src/datasource.ts). Distinguish initialization traffic from repeated panel queries before deciding the patch failed.
