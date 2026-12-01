# How to Preserve Kubernetes Metadata When Applying a Fluent Bit Parser Filter

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Kubernetes, Logging

Description: Keep Kubernetes metadata through Fluent Bit parser filters by choosing reserve_data and preserve_key deliberately and checking the record before and after parsing.

A log can arrive with a namespace, pod name, and labels, then lose all of them after its application message is parsed. When that happens, changing Kubernetes API permissions is unlikely to help: the metadata was already present before the transformation.

The Fluent Bit parser filter replaces the record with its parsed fields by default. Set `reserve_data` when the original record contains metadata you need to retain.

## Separate metadata retention from source-field retention

The [parser filter reference](https://docs.fluentbit.io/manual/data-pipeline/filters/parser) defines two independent options:

| Configuration | Other original fields | Original parsed source field |
|---|---|---|
| `reserve_data: false`, `preserve_key: false` | Removed | Removed |
| `reserve_data: true`, `preserve_key: false` | Kept | Removed |
| `reserve_data: true`, `preserve_key: true` | Kept | Kept |

Both options default to false. If the filter parses `log`, the `kubernetes` object is an “other original field.” Turning on `preserve_key` alone preserves the raw `log` string, not the rest of the metadata.

This distinction lets you retain useful identity fields without storing the same application payload twice. Keep the raw string while troubleshooting if it helps, then make its retention an explicit schema decision.

## Reproduce the transformation without a cluster

Use a synthetic record that already contains metadata. The [Dummy input](https://docs.fluentbit.io/manual/data-pipeline/inputs/dummy) is useful here because it tests the parser boundary without requiring API access, mounted log files, or a running Kubernetes cluster.

Save this as `fluent-bit.yaml`:

```yaml
service:
  flush: 1

parsers:
  - name: application_json
    format: json

pipeline:
  inputs:
    - name: dummy
      tag: metadata.lab
      samples: 1
      dummy: '{"log":"{\"level\":\"error\",\"message\":\"checkout failed\"}","stream":"stdout","kubernetes":{"namespace_name":"shop","pod_name":"checkout-abc","labels":{"app":"checkout"}}}'

  filters:
    - name: parser
      match: metadata.lab
      key_name: log
      parser: application_json
      reserve_data: true
      preserve_key: false

  outputs:
    - name: stdout
      match: metadata.lab
      format: json_lines
      json_date_key: false
```

The parser definition uses the documented [YAML parsers section](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/parsers-section). Run the lab in the foreground:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

After the one sample appears, stop the process with Ctrl-C. The [stdout output](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output) should show `level` and `message` as parsed fields, retain `stream` and the complete `kubernetes` object, and omit `log`. Its date-field suppression only simplifies this inspection.

Change `reserve_data` to `false` and rerun the disposable lab. The metadata should disappear after successful parsing. Restore `true` before applying the intended configuration. That comparison demonstrates a filter retention problem rather than a Kubernetes enrichment failure.

## Check how your Kubernetes filter handles the message

The [Kubernetes filter](https://docs.fluentbit.io/manual/data-pipeline/filters/kubernetes) enriches records with pod information. It can also parse and merge a JSON `log` field when `merge_log` is enabled. If merging succeeds and `keep_log` is false, the source field can be removed before a later parser filter reaches it.

Choose one application parsing path. If a separate parser filter owns application JSON parsing, use a sequence like this fragment in your existing Kubernetes pipeline:

```yaml
filters:
  - name: kubernetes
    match: 'kube.*'
    merge_log: false

  - name: parser
    match: 'kube.*'
    key_name: log
    parser: application_json
    reserve_data: true
    preserve_key: false
```

This is only the filter section: retain your working Tail input, tag layout, Kubernetes connectivity, parser definition, and outputs. If the Kubernetes filter already performs the application JSON merge correctly, a second parser may be unnecessary. Inspect that output before adding another transformation.

## Verify metadata across the full route

Capture one representative record before parsing and the corresponding record after it. Compare the complete `kubernetes` object, including labels you actually use for queries and alerts. A record count alone cannot reveal lost identity fields.

If metadata is absent before parsing, investigate enrichment configuration and Kubernetes access. If it survives parsing but disappears at the destination, inspect later transformations and output mapping. Those are different boundaries and need different fixes.

Keep application field names distinct from infrastructure metadata. `reserve_data` is a retention switch, not a guarantee that colliding field names have the semantics you intended. Include an application payload containing a conflicting key in your schema tests, and prefer a nested application object when names cannot be controlled.

Finish by querying a uniquely identified log in the real backend. Verify that namespace, pod, and required labels are still available alongside the parsed application fields. That is the behavior the collector change needs to preserve.
