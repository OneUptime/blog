# How to Guard Optional Nested Helm Values Before Applying Template Defaults

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Guard optional Helm value objects before reading their children, then test missing values, explicit overrides, and malformed input.

A chart can render correctly with its usual values file and fail when a user removes an optional section. This expression looks safe:

```gotemplate
{{ .Values.service.type | default "ClusterIP" }}
```

But Helm must evaluate the nested access before calling `default`. If `service` is missing, rendering can stop before the fallback is reached. A reliable template checks the parent object first, then applies a default to the leaf. This guide uses a small ConfigMap to make the behavior visible without installing anything.

## Define the behavior before writing the guard

For this example, the `service` section is optional. Omitting it or supplying an empty object should select `ClusterIP`. Supplying `service.type: NodePort` should preserve that string. An empty string should also select the default. A scalar in place of the object, or a non-string type, should produce an explanatory error.

This is a contract for this example, not a universal rule for chart values. In particular, do not reuse an empty-value default for a boolean option where `false` is meaningful. Helm's [function reference](https://helm.sh/docs/v3/chart_template_guide/function_list/#default) defines several types as empty, including `false` and zero.

Create `demo/Chart.yaml`:

```yaml
apiVersion: v2
name: demo
version: 0.1.0
```

Start `demo/values.yaml` with no service defaults:

```yaml
{}
```

Keeping this fixture minimal is useful. A populated default `service` object could hide the missing-parent case you intended to test.

## Validate each object before reading its children

Put the following in `demo/templates/configmap.yaml`:

```gotemplate
{{- $service := dict -}}
{{- if hasKey .Values "service" -}}
  {{- if not (kindIs "map" .Values.service) -}}
    {{- fail "service must be an object when provided" -}}
  {{- end -}}
  {{- $service = .Values.service -}}
{{- end -}}
{{- if hasKey $service "type" -}}
  {{- if not (kindIs "string" (get $service "type")) -}}
    {{- fail "service.type must be a string when provided" -}}
  {{- end -}}
{{- end -}}
{{- $serviceType := get $service "type" | default "ClusterIP" -}}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-service-settings
data:
  service-type: {{ $serviceType | quote }}
```

The initial dictionary gives the rest of the template a known object. A supplied parent replaces that dictionary only after its kind is checked. Notice the assignment operator `=` inside the conditional: it updates the existing variable. Declaring a new variable there with `:=` would give it a narrower scope.

Once the parent is safe, `get` can retrieve the leaf. The result is quoted because ConfigMap data contains strings. A production Service template can use the same computed value in its `spec.type` field.

For a deeper path such as `service.transport.type`, repeat the object check at the `transport` boundary. This is slightly longer than a chain of dots, but the resulting failure tells the chart user which field needs correcting. The checks use Helm's documented [dictionary and reflection functions](https://helm.sh/docs/v3/chart_template_guide/function_list/).

## Add a schema for earlier feedback

Save this as `demo/values.schema.json`:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "service": {
      "type": "object",
      "properties": {
        "type": {"type": "string"}
      }
    }
  }
}
```

Neither property is required. The schema describes optional structure; the template still chooses the fallback. Helm validates the merged values against chart schemas during commands including `helm template`, as described in its [chart schema documentation](https://helm.sh/docs/v3/topics/charts/#schema-files).

Be explicit about nulls. This schema does not allow null for either field. Helm's value merging can also remove keys whose override is null, depending on the defaults involved. Test the final merged behavior of your actual chart instead of treating null as interchangeable with an empty object.

## Exercise the missing and malformed cases

Run these from the directory containing `demo`:

```bash
helm template example ./demo
helm template example ./demo --set service.type=NodePort
helm template example ./demo --set-string service.type=
```

The first and third render `service-type: "ClusterIP"`; the second renders `"NodePort"`. Also create a values file containing `service: {}` and render it with `-f` to cover an explicitly empty parent.

These cases should fail:

```bash
helm template example ./demo --set service=wrong
helm template example ./demo --set service.type=true
```

To exercise the template's own error messages separately from the schema in a development fixture, repeat those invalid cases with `--skip-schema-validation`. That is a diagnostic step, not a deployment setting.

The examples were checked with Helm 3.22.1 and 4.3.2 using missing parents, empty parents, explicit strings, empty strings, and invalid scalar types. No Kubernetes API was required.

Helm also offers `dig` for walking dictionaries with a missing-key fallback. It is useful when the intermediate values are known to be dictionaries; it does not replace validation of malformed input. Choose the shorter form when your schema and input contract justify it, and keep explicit guards where a clear failure is part of the chart's interface.
