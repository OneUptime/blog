# How to Keep Explicit False Values from Being Replaced by True in Helm Templates

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Preserve explicit false Helm values with presence and type checks, and test missing, true, false, and string inputs in rendered manifests.

A Helm template can turn an explicit `false` into `true` when it uses `default true`. The function treats false as an empty value. If false means “disable this feature,” test whether the key exists instead of asking whether its value is empty.

This is easy to reproduce without a cluster. The examples below were rendered with Helm 3.22.1 and 4.3.2 and use a ConfigMap so the output is easy to inspect.

## Reproduce the surprising default

Suppose the chart contains:

```yaml
featureEnabled: false
```

And the template contains:

```yaml
data:
  feature-enabled: {{ .Values.featureEnabled | default true | quote }}
```

The rendered value is `"true"`. Helm's [default function reference](https://helm.sh/docs/v3/chart_template_guide/function_list/#default) lists false among the values considered empty. The expression is behaving as designed, but that behavior does not match the feature flag's intended contract.

Changing the pipeline to `coalesce` or `or` does not solve the underlying distinction: those also select based on emptiness. Likewise, `required` is not a way to require that a boolean key be present while accepting false.

## Distinguish presence from value

Put this complete template in `templates/configmap.yaml`:

```yaml
{{- $enabled := true -}}
{{- if hasKey .Values "featureEnabled" -}}
  {{- if not (kindIs "bool" .Values.featureEnabled) -}}
    {{- fail "featureEnabled must be a boolean" -}}
  {{- end -}}
  {{- $enabled = .Values.featureEnabled -}}
{{- end -}}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-settings
data:
  feature-enabled: {{ $enabled | quote }}
```

The [dictionary functions](https://helm.sh/docs/v3/chart_template_guide/function_list/#haskey) include `hasKey`, which asks whether the map contains a key. The type check prevents the string `"false"` from silently standing in for a boolean. The assignment uses `=` so it changes the existing variable instead of declaring a new variable scoped to the `if` block.

The result is a clear three-way contract: missing means the chart's chosen default, true enables, and false disables. The ConfigMap stores strings, so this example quotes the rendered value. If you are writing a Kubernetes field whose schema expects a boolean, render a boolean in that field instead of copying the ConfigMap's quoting choice.

## Reject strings at the values boundary

You can also express the type in `values.schema.json`:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "featureEnabled": {"type": "boolean"}
  }
}
```

This schema permits omission but rejects a present non-boolean value. The template guard remains useful if a caller deliberately skips schema validation. Do not rely on JSON Schema's `default` annotation to populate Helm values; put chart defaults in `values.yaml` or make the fallback explicit in the template.

For a simpler chart contract, set `featureEnabled: true` in `values.yaml` and render the validated value directly. A user-supplied false will override that default through Helm's [values precedence](https://helm.sh/docs/v3/chart_template_guide/values_files/). The explicit presence check is useful when the template itself must handle a missing optional key.

## Render the full input matrix

Start the test chart with an empty `values.yaml` containing `{}` and run:

```bash
helm template flag-test ./flag-chart
helm template flag-test ./flag-chart --set featureEnabled=true
helm template flag-test ./flag-chart --set featureEnabled=false
helm template flag-test ./flag-chart --set-string featureEnabled=false
```

Expect these outcomes:

| Input | Expected result |
| --- | --- |
| Key omitted | `feature-enabled: "true"` |
| Boolean true | `feature-enabled: "true"` |
| Boolean false | `feature-enabled: "false"` |
| String `"false"` | Validation error |

Also test values files, because quoted YAML text and unquoted booleans have different types. Include explicit null in your chart's policy tests; null can interact with Helm's value merging, and it should not be casually treated as another spelling of false.

As a negative control, restore the original `default true` expression and rerun the false case. The fixture should expose the regression by producing true. Then restore the corrected template and require false again. Both tested Helm versions showed this behavior.

## Check helpers and overrides

Search helper templates for defaults applied after your initial check. A helper can receive the correct false and replace it later. Trace the value through the final rendered field, not just through a debug print near its input.

Use the same test cases for parent overrides and aliased subcharts if the flag crosses chart boundaries. Finally, review saved release values before changing a chart default: a corrected template can change behavior that an existing release accidentally relied on. The desired outcome is explicit and testable boolean behavior for each supported input, with no accidental conversion of “disabled” into “enabled.”
