# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, SELinux, Security, Storage, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go
- https://v1-36.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/#selinuxwarningcontroller
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/controller/volume/selinuxwarning/metrics.go
- https://kubernetes.io/blog/2026/04/22/breaking-changes-in-selinux-volume-labeling/
- https://prometheus.io/docs/prometheus/latest/querying/operators/#comparison-binary-operators
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/volume/util/selinux.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/volumemanager/cache/desired_state_of_world.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controller/volume/selinuxwarning/metrics.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controller/volume/selinuxwarning/selinux_warning_controller.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controller/volume/selinuxwarning/cache/volumecache.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/controller/volume/selinuxwarning/cache/conflict.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/core/v1/types.go

## Review and checks

- {"name": "Exact shell and jq examples", "result": "passed", "evidence": "[local validation fixture]", "scope": "Four bash fence syntax checks. Exact inventory jq tests init/regular/ephemeral consumers, unrelatedclaim/container exclusion, raw unset policy, label overrides, subPaths and missing/null/empty inputs. Exact CSI jq preserves true/false/unset. Kubectl lines not executed."}
- {"name": "Conflict metric query", "result": "passed", "evidence": "[local validation fixture]", "output": "[local validation fixture]", "scope": "Nativepromtool3.16 tests exact gauge query against both property types; positive conflicts retained, zero excluded, absentseries remains absent."}
- {"name": "Exact merge patch and pinned API types", "result": "passed", "evidence": "[local validation fixture]", "harness": "[local validation fixture]", "scope": "NativeGo1.27.4 uses json-patchv4.13.0 JSONMergePatch on twoDeploymentfixtures, preserves labels/fsGroup/allotherfields, strictdecodes updatedDeployment withk8s.io/api v0.36.0 and assertsRecursive. This is not API semantic/admission/runtime validation."}
- {"name": "Sources, links and final structure", "result": "passed", "evidence": "[local validation fixture]", "links": "[local validation fixture]", "structure": "[local validation fixture]", "artifacts": "[local validation fixture]", "scope": "Exact sourcehashes and API-modulematch; originaltitle/existingtags/READMEonly;7finalfences matchsuccessfulattempt;6articlelinks+2technicaldocs200."}
- {"check": "Prior evidence and exact examples, freshly verified", "evidence": "[local validation fixture]", "result": "README and all prior artifact hashes match;7exact fences and4fresh Bash syntax checks pass. Read prior native merge-patch harness/result (only policy changes, labels/fsGroup preserved), promtool positive/zero/absent cases and jq inventory checks. Previous successful native checks not rerun without new concern."}
- {"check": "Fresh primary-source review", "result": "Browsed1.36 security-context guide, pinned feature/API sources, metrics implementation and upstream migration discussion. API confirms explicit MountOption needs broad gate, unset behavior depends on access mode, and all sharers should use same policy. No discrepancy found."}
- {"check": "Limits", "result": "No live API request, patch, rollout, controller change, CSI mount or SELinux enforcement test. Recursive is not a compatibility/access guarantee; maintenance cutover remains environment-specific."}
- {"name": "Independent substantive coverage", "result": "passed", "evidence": "root-coverage-00860.json", "details": "Full existing related guides and new README read; new operational preflight and coordinated migration fill genuine scope gap."}
- {"name": "Independent official source review", "result": "passed", "evidence": "root-sources-00860.json", "details": "Pinned1.36 feature/API/metrics/controller/cache source and versioned official documentation verified. Three gate states, contextual unset policy, CSI capability, both conflict properties, normal events without type filter, cross-namespace identity suppression and potential colocation all consistent. Recursive is not a permission grant."}
- {"name": "Exact native examples and artifacts", "result": "passed", "evidence": "root-artifact-review-00860.json", "details": "Seven fences match successful attempt. Read Python verifier, Go patch harness, fixture results and PromQL tests; inventory covers init/regular/ephemeral consumers and null/missing, merge patch only changes policy, gauge covers both properties and absent/zero. All commands exit0; artifact/source/runtime hashes verified."}
- {"name": "History and repository scope", "result": "passed", "details": "README-only, metadata matches immutable scope, sources linked. No hidden failed native attempt; earlier research filename correction retained. Six article links include author link; five technical citations plus two additional technical docs checked200."}

## Limitations

- No live API-server dry run, admission, rollout, kube-controller-manager configuration change, Prometheus scrape, CSI mount or SELinux enforcement test.
- Synthetic snapshot transformations and typed decoding do not prove API semantic validity or storage sharing compatibility.
- Deploymentfixtures test JSONMergePatch semantics; actual workload owners, controllers, labels, shutdown/unmount timing and storage capability must be checked in targetcluster.
- No automatic determination of final runtimeSELinuxlabel, no assertionRecursivepermitsotherwiseincompatiblefileaccess.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `d93161e286b6d2e1798d825c6ece14ca7a4a6277fabcc068cfe226c64945a66d`
