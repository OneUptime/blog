# How to Apply Different Fluent Bit Parsers to stdout and stderr in the Same Kubernetes Pod

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Kubernetes, Logging, Troubleshooting

Description: Use stream-specific Kubernetes annotations to parse JSON on stdout and text on stderr while preserving container metadata and original log content.

An application can write JSON access records to stdout and plain-text errors to stderr. Applying one JSON parser to both streams leaves the error records unstructured. Fluent Bit's Kubernetes filter supports parser annotations that select a registered parser by stream and, optionally, by container name.

There are two parsing stages to keep separate. Tail first decodes the container runtime's CRI or Docker record. The Kubernetes filter then parses the application payload inside the resulting `log` field.

## Register the application parsers

Add these definitions to the top-level `parsers` section of your Fluent Bit YAML configuration:

```yaml
parsers:
  - name: app_stdout_json
    format: json

  - name: app_stderr_text
    format: regex
    regex: '^(?<level>ERROR|WARN) (?<component>[^:]+): (?<message>[^\r\n]+)[\r\n]*$'
```

The first parser expects a JSON object. The second recognizes records such as `ERROR payments: upstream timed out`, allowing a trailing line ending. It intentionally does not match arbitrary text, so failures remain visible during validation.

Fluent Bit supports these definitions directly in YAML or in a separate parser file loaded through `service.parsers_file`. The [parser-section reference](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/parsers-section) describes both forms. An annotation names an existing parser; it cannot create a parser definition.

These definitions do not replace the event timestamp. They extract application fields while retaining the timestamp established earlier in the pipeline. If the application supplies its own timestamp, configure and test the corresponding parser time settings separately.

## Enable annotation-driven merging

This configuration fragment assumes the usual node log mounts, a writable state directory, and a Fluent Bit service account that can read pod metadata:

```yaml
pipeline:
  inputs:
    - name: tail
      tag: kube.*
      path: /var/log/containers/*.log
      db: /var/lib/fluent-bit/containers.db
      multiline.parser: docker, cri
      skip_long_lines: true

  filters:
    - name: kubernetes
      match: kube.*
      kube_tag_prefix: kube.var.log.containers.
      merge_log: true
      merge_log_key: application
      keep_log: true
      k8s-logging.parser: true

  outputs:
    - name: stdout
      match: kube.*
      format: json_lines
```

Merge the parser definitions and pipeline into your real configuration rather than creating duplicate top-level sections. The Tail wildcard expands the filename into the tag; the Kubernetes filter's prefix must match that tag convention. The [Tail reference](https://docs.fluentbit.io/manual/data-pipeline/inputs/tail) documents filename-based tag expansion.

`merge_log` enables processing of the application payload. `merge_log_key` places extracted fields beneath `application`, avoiding accidental collisions with top-level metadata. `keep_log: true` retains the source payload for comparison. The `k8s-logging.parser` option permits pods to select registered parsers. These controls are described in the [Kubernetes filter reference](https://docs.fluentbit.io/manual/data-pipeline/filters/kubernetes).

## Attach annotations to the application pod

For an existing Deployment whose container is named `app`, merge this fragment into the pod template:

```yaml
spec:
  template:
    metadata:
      annotations:
        fluentbit.io/parser_stdout-app: app_stdout_json
        fluentbit.io/parser_stderr-app: app_stderr_text
```

The suffix after the hyphen is the container's `name`, not its image name or the Deployment name. Place annotations on `spec.template.metadata` so new pods receive them. A Deployment's own top-level annotations do not automatically become pod annotations; Kubernetes describes the [pod template](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#pod-template) as the specification used to create replacement pods.

To apply each parser to that stream across every container in the pod, omit the container suffix:

```yaml
metadata:
  annotations:
    fluentbit.io/parser_stdout: app_stdout_json
    fluentbit.io/parser_stderr: app_stderr_text
```

This second fragment belongs to a Pod's metadata. Choose one annotation scheme for the test. Avoid adding a broad `fluentbit.io/parser` at the same time until the intended override behavior is clear. The [Kubernetes property implementation](https://github.com/fluent/fluent-bit/blob/v5.1.4/plugins/filter_kubernetes/kube_property.c) defines the stream and container forms.

## Verify both streams and a failed match

Have the application emit these two records through its normal logger:

```text
stdout: {"level":"INFO","message":"stdout-parser-check","request_id":"case-15"}
stderr: ERROR payments: stderr-parser-check
```

The `stdout:` and `stderr:` prefixes above identify destinations; they are not part of either payload. An interactive `kubectl exec` command's own stdout is not a substitute for an application record written through the container's normal logging path.

Inspect the actual pod annotations and the collected records:

```bash
kubectl -n application get pod APP_POD -o yaml
```

The stdout record should retain `stream: stdout`, Kubernetes metadata, the original `log`, and `application.request_id`. The stderr record should have `stream: stderr` and extracted `application.level`, `application.component`, and `application.message`.

Then emit an unmatched stderr line such as `unstructured diagnostic`. Confirm that the original `log` survives without invented fields. The Kubernetes filter chooses one parsing path: a suggested parser, otherwise `merge_parser`, otherwise JSON. A selected parser failure does not trigger a chain of fallback parsers.

If annotations appear ineffective, check parser registration, the exact container name, the preserved `stream` field, metadata lookup errors, and the tag prefix. Test newly created pods after updating the template because metadata caching can complicate in-place annotation experiments. Once both streams work, restore the production output and verify the same fields in the destination before deciding whether to remove the original payload.
