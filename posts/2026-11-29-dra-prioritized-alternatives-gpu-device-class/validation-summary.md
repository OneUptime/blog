# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, GPU, DRA

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/scheduler/framework/plugins/dynamicresources/dynamicresources.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/resource/v1/types.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/resource/validation/validation.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go
- https://v1-36.docs.kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/#prioritized-list
- https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/
- https://kubernetes.io/docs/tasks/configure-pod-container/assign-resources/allocate-devices-dra/
- https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-scheduling/4816-dra-prioritized-list/README.md
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/apis/resource/v1/defaults.go
- https://v1-36.docs.kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/

## Review and checks

- {"name": "Coverage gate", "result": "passed", "evidence": "[local validation fixture]", "scope": "Catalog first; 128 preserved candidates; three full existing articles; whole-post targeted search no hits."}
- {"name": "Final YAML strict decoding and reference checks", "result": "passed", "evidence": "[local validation fixture]", "details": "[local validation fixture]", "scope": "Kubernetes API/apimachinery v0.36.0; final ResourceClaimTemplate/Pod; request/count/name relationships; rejected unknown subrequest adminAccess as negative control. This is not semantic API admission."}
- {"name": "Shell and repository structure", "result": "passed", "evidence": "[local validation fixture]", "scope": "All6 shell fences bash -n; exact Todo title, current tags, README-only folder, balanced fences, no trailing whitespace."}
- {"name": "Exact jq query outputs", "result": "passed", "evidence": "[local validation fixture]", "scope": "Bound/unbound Pod; preferred1/fallback2/pending0 claim results. Final query text extracted from README, not separately rewritten."}
- {"name": "Version-pinned claims and kubectl command review", "result": "passed", "evidence": "[local validation fixture]", "scope": "Official docs and pinned implementation checked. get/describe/apply/dry-run commands reviewed and shell-parsed, not executed against a Kubernetes API."}
- {"name": "Scope protection", "result": "passed", "scope": "git diff --check clean; git diff --name-only and cached --name-only empty. Only new post README is intended untracked repository output. No Todo, Blogs.json, Tags.md, Topics.md, index, or commit changes."}
- {"name": "Substantive coverage", "result": "passed", "evidence": "root-coverage-00865.json", "details": "Full existing DRA exactly-only guide read; whole-post feature/firstAvailable search no hits. Author additional health/device-plugin reads and prior128 no match."}
- {"name": "Independent source/content review", "result": "passed", "evidence": "root-sources-00865.json", "details": "Scheduler checks every class and implements alternative-rank scoring despite stale API comment. Gate GA/defaulttrue not locked; oneof/max8, class/count/selector requirements, top-level request, status main/subrequest and immutable specs verified. Full final guide read."}
- {"name": "Exact examples and native evidence", "result": "passed", "evidence": "root-artifact-review-00865.json", "details": "25artifacts,4source hashes and native module types match;8fences,2typed manifests with alias/count references and unknown-field negative control;6shellsyntax checks;5exact jq cases including unbound/pending. Native main and saved outputs inspected."}
- {"name": "Citations/limits/structure", "result": "passed", "evidence": "item-00865-links.json", "details": "All6technical links200, anchor verified; README-only, no failures, no admission/scheduling/GPU test claim. kubectl commands source-reviewed/syntax checked only."}

## Limitations

- No live Kubernetes control plane, scheduler allocation, DRA driver, kubelet preparation, GPU, container image pull, or application execution was tested.
- kubectl is not installed in the validation PATH; cluster commands were source-reviewed and parsed with bash -n. Server dry-run/apply examples are instructions for the reader, not executed checks.
- Native API strict decoding detects field/shape errors but does not run admission, feature-gate strategy, semantic validation, or cross-object existence checks.
- Status snapshots are explicitly synthetic and prove only the exact jq projection/filter behavior, not scheduler output or hardware readiness.
- Classes and trainer image are clearly marked substitutions. Real class selector semantics, capacity, topology, and application compatibility require environment-specific testing.
- Core fallback and scoring semantics were checked in version-pinned upstream source; the full scheduler was not compiled or recreated.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `9a057ba13299b36692e672f1f9588f2476fca7b2aa3ebd7c88b8d94cf8278492`
