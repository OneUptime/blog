# How to Make Helm Chart JSON Schemas Self-Contained for Air-Gapped Validation

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Helm, Kubernetes, DevOps

Description: Bundle Helm values schemas with internal references and test valid and invalid values in both source charts and packaged archives.

A chart can be fully downloaded and still try to contact the internet during `helm template`. One cause is a `values.schema.json` file whose `$ref` points to a remote document. Package the schema's dependencies along with the chart so validation can run inside the disconnected environment.

This walkthrough was tested with Helm 3.22.1 and 4.3.2. It keeps values validation enabled and uses a small schema with an internal reference. Helm's [chart documentation](https://helm.sh/docs/v3/topics/charts/#schema-files) explains when values schemas are applied; this check is separate from validating resources against a Kubernetes API server.

## Find references that need another document

Inspect the parent chart and every dependency you plan to enable. This command finds references in an unpacked chart tree:

```bash
rg -n '"\$(ref|schema|id)"' ./observability-chart
```

For dependencies stored as `.tgz` archives, unpack a copy in a review directory before searching them. A search of the parent directory cannot inspect compressed child files.

Distinguish these fields carefully. `$ref` identifies another schema location to resolve. `$schema` identifies the JSON Schema dialect. `$id` can change the base URI used to resolve relative references. A familiar draft-07 `$schema` URL is not equivalent to a custom remote `$ref`; do not remove every URL indiscriminately.

For example, this property depends on another document:

```json
{
  "properties": {
    "replicaCount": {
      "$ref": "https://schemas.example.test/common.json#/definitions/replicas"
    }
  }
}
```

Helm's [versioned schema loader](https://github.com/helm/helm/blob/v3.22.1/pkg/chartutil/jsonschema.go) supports HTTP loading. A local chart path therefore does not establish that schema evaluation is independent of the network.

## Move the definition into the same schema

On the connected preparation machine, obtain and review the referenced schema and any references it contains. Preserve its license where required. For this small example, put the relevant definition inside `values.schema.json` and use a fragment-only reference:

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "definitions": {
    "replicas": {
      "type": "integer",
      "minimum": 1,
      "maximum": 5
    }
  },
  "properties": {
    "replicaCount": {"$ref": "#/definitions/replicas"}
  },
  "required": ["replicaCount"]
}
```

Use these chart defaults:

```yaml
replicaCount: 2
```

Do not copy an arbitrary large schema and assume changing one URL completes the job. Nested `$id` values can introduce new resolution scopes, and copied definitions may themselves refer to other documents. For complex schemas, use a bundler that understands the selected dialect, inspect its output, and retain semantic tests for valid and invalid values.

A fragment-only reference in one self-contained document is convenient because it does not depend on the working directory or a neighboring file surviving packaging. Merely downloading `common.json` beside the chart does not rewrite a remote `$ref` to use that file.

## Test success and failure before packaging

Run both a valid case and an intentionally invalid case:

```bash
helm version --short
helm template schema-check ./observability-chart --set replicaCount=2
helm template schema-check ./observability-chart --set replicaCount=0
```

The render with `replicaCount=2` should succeed. The render with `replicaCount=0` must fail with a schema constraint error. If both succeed, confirm that the file is named `values.schema.json`, the values path matches the schema, and schema validation has not been disabled.

Then package and test the actual archive you will transfer:

```bash
mkdir -p bundle
helm package ./observability-chart --destination ./bundle
helm template schema-check ./bundle/observability-chart-0.1.0.tgz \
  --set replicaCount=2
```

Replace the archive name with the chart's real name and version. Test invalid values against the archive too. The packaged form catches omissions that a working-directory test can miss.

## Rehearse without external schema access

Repeat the checks in your disconnected build environment with a fresh Helm configuration and cache. Include the value combinations that enable different subcharts: dependency schemas can introduce remote references even when the parent's schema is self-contained.

The local fixture for this guide first used an unreachable loopback `$ref` and confirmed a loading failure. Replacing it with the internal definition allowed valid values and rejected invalid values on both tested Helm versions, including the packaged chart. That is a focused schema-loading test; it does not prove every deployment dependency is offline-ready.

The [template command reference](https://helm.sh/docs/v3/helm/helm_template/) documents `--skip-schema-validation`. Use that only as an explicit diagnostic or accepted bypass. It removes a check instead of making the schema portable, so a successful render with that flag is not evidence that the bundled schema works.

Keep the resulting schema, chart archive, Helm version, and valid/invalid fixtures together. Chart dependencies, container images, hooks, and any cluster-dependent template logic still need their own offline preparation, but schema validation should no longer depend on a remote document being available.
