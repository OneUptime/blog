# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CRD, Validation, CEL

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/kubernetes/apiextensions-apiserver/v0.37.0/pkg/apiserver/schema/cel/validation.go
- https://raw.githubusercontent.com/kubernetes/apiextensions-apiserver/v0.37.0/pkg/apis/apiextensions/v1/types_jsonschema.go
- https://github.com/kubernetes/apiextensions-apiserver/blob/v0.37.0/pkg/features/kube_features.go
- https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/
- https://github.com/kubernetes/apiextensions-apiserver/blob/v0.37.0/pkg/apiserver/schema/cel/validation_test.go
- https://github.com/kubernetes/apiextensions-apiserver/blob/v0.37.0/pkg/apiserver/validation/ratcheting.go

## Review and checks

- {"name": "Exact schema decoding and native CEL validation", "result": "passed", "evidence": "[local validation fixture]", "scope": "Go 1.27.4 and native apiextensions-apiserver v0.37.0. All three final YAML fragments strictly decoded, converted to structural schemas and exercised with actual CEL validator plus explicit old/new correlation. Twenty cases assert acceptance, warning counts and nonnegative runtime budget: 7 field, 4 parent, 7 optionalOldSelf and 2 ordinary transition negative controls. Controls are not recommended guide policy."}
- {"name": "Exact patch and final fences", "result": "passed", "evidence": "[local validation fixture]", "scope": "Native parser verified the exact merge patch changes only spec.replicas to 2. All four final fences match executed fixtures byte for byte; shell fence passes bash -n. Citation-only correction requires no native rerun."}
- {"name": "Official source and documentation review", "result": "passed", "evidence": "[local validation fixture]", "scope": "Focused version table, CEL correlation/equality, oldSelf exceptions, optionalOldSelf, lists and non-ratcheted schema changes. No broad upstream build or behavior replica."}
- {"name": "Coverage, metadata and ownership", "result": "passed", "evidence": "[local validation fixture]", "scope": "Exact title/Todo, catalog/prior gate, existing tags, current article hashes, sequential queue and baseline confirmed; tracked/staged files unchanged; sole new post file is README.md."}
- {"scope": "Entire README independently read; final anchor correction checked. Current official CRD documentation and pinned CEL/API/OpenAPI implementation reviewed; read scopes recorded.", "evidence": "[local validation fixture]"}
- {"scope": "Full native Go fixture and actual log/JSON independently read. Twenty synthetic cases execute actual apiextensions-apiserver v0.37.0 CEL validator with correlation, warnings and runtime budget assertions. Exact patch shape and four final fences verified; adequate passing evidence reused.", "evidence": "[local validation fixture]"}
- {"scope": "All 24 artifact hashes, four source hashes and four exact fences verified.", "evidence": "[local validation fixture]"}
- {"scope": "Four citations HTTP200; all three final Kubernetes anchors verified. Original failed anchor check remains preserved.", "evidence": "[local validation fixture]"}
- {"scope": "Catalog, prior inventory, corpus search and substantive general CEL guide review establish missing ratcheting upgrade workflow.", "evidence": "[local validation fixture]"}

## Corrections

- {"type": "Documentation anchor correction", "before_sha256": "78ed0c8230da3b0e00d04bf9af884f45c36f63f90e86f15d26f2c2b8851723c5", "after_sha256": "aa0f4357648ef48c762ee7b36e2ca53bce9bf472ec61803fee1f1155524c2a12", "old_fragment": "#the-optionaloldself-field", "new_fragment": "#field-optional-oldself", "evidence": "[local validation fixture]", "fences_changed": false}

## Limitations

- No live Kubernetes cluster, API-server admission, CRD installation, real persisted historical object, server-side dry-run, controller update or status-subresource operation was executed.
- The native matrix executes CEL for schema fragments and synthetic old/new spec objects with explicit correlation. It does not execute full OpenAPI required/minimum/maximum validation, defaulting, conversion, mutating admission, webhooks or permissions.
- List correlation and non-ratcheted schema exceptions are supported by official documentation and pinned source review, not runtime cases in this focused matrix.
- Historical articles assessed for coverage only; their commands were not revalidated.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `61ab76d3f03419a9410d08477935a7009371eb10254825dec75ac270d73f0125`
