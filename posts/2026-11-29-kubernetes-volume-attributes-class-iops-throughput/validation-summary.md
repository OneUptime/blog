# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, Storage, AWS, EBS, Performance

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/v1.68.0/docs/modify-volume.md
- https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/v1.68.0/docs/parameters.md
- https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/v1.68.0/examples/kubernetes/modify-volume/manifests/volumeattributesclass.yaml
- https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/v1.68.0/examples/kubernetes/modify-volume/README.md
- https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/v1.68.0/pkg/driver/controller.go
- https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/v1.68.0/pkg/driver/controller_modify_volume.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/storage/v1/types.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go
- https://v1-36.docs.kubernetes.io/docs/concepts/storage/volume-attributes-classes/
- https://docs.aws.amazon.com/ebs/latest/userguide/monitoring-volume-modifications.html
- https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html
- https://docs.aws.amazon.com/ebs/latest/userguide/ebs-modify-volume.html

## Review and checks

- {"name": "Exact native API decoding and patch shape", "result": "passed", "evidence": "[local validation fixture]", "scope": "Go 1.27.4; Kubernetes API v0.36.0 typed strict JSON decoding after strict YAML conversion; exact VAC fields and exact matching preview/apply PVC patch. Numeric IOPS and unknown top-level field are expected negative controls. Not API-server validation."}
- {"name": "Final exact fences, shell syntax and jq programs", "result": "passed", "evidence": "[local validation fixture]", "scope": "All nine fences match README; eight shell fences pass bash -n; eight extracted jq programs tested. Nine native synthetic PVC states cover requested-only, pending, progressing, infeasible, unknown, changed desired, and applied states; native PV extraction and synthetic AWS states/empty result checked."}
- {"name": "Official behavior and version source review", "result": "passed", "evidence": "[local validation fixture]", "scope": "Pinned source and official docs support opaque mutable driver parameters, immutable classes/mutable PVC reference, current/status meaning, EBS parameter units, cloud optimization and cancellation versus rollback. No upstream system or cloud build."}
- {"name": "Coverage and prior-candidate gate", "result": "passed", "evidence": "[local validation fixture]", "scope": "Current catalog and preserved inventory checked; writer targeted overlaps plus root independent corpus/substantive review reused honestly."}
- {"name": "Repository format and ownership", "result": "passed", "evidence": "[local validation fixture]", "scope": "Exact Todo title, valid existing tags, one README only, exact queue position and baseline HEAD, no tracked or staged edits."}
- {"scope": "Entire final README read; final citation-only changes separately inspected. Driver/API/status/rollback claims independently source reviewed.", "evidence": "[local validation fixture]"}
- {"scope": "Full exact Go checker, Python query checker and actual native/query outputs inspected; adequate passes reused without rerun. Nine fences, eight shell syntax checks, eight exact jq programs, nine PVC cases and AWS projection/empty cases.", "evidence": "[local validation fixture]"}
- {"scope": "All53 artifact hashes and9 source hashes match; nine exact fences match final README.", "evidence": "[local validation fixture]"}
- {"scope": "Eight citations: three AWS pages HTTP200; five GitHub HTML pages503 twice, same pinned raw sources HTTP200 and exact reviewed hash match. Valid URL/revision; transient HTML availability limitation retained. No fragments.", "evidence": "[local validation fixture]"}
- {"scope": "New workflow justified by substantive existing coverage check; old guides provision or resize capacity.", "evidence": "[local validation fixture]"}

## Corrections

- {"type": "citation only", "detail": "Added official EKS provisioner distinction and AWS modification-limits links after parent review. Executable fences did not change, and final extraction checks confirmed exact equality."}

## Limitations

- No live Kubernetes cluster, EBS CSI deployment, external-resizer, admission/RBAC or server dry-run was available; kubectl commands were syntax checked and source reviewed only.
- No AWS account/API, IAM check, provider volume modification, performance measurement or application workload was executed.
- Strict typed decoding verifies field/type shape, not complete Kubernetes admission validation or merge-patch server behavior.
- PVC/PV status fixtures are synthetic native API objects, not observed controller transitions. AWS response fixtures are synthetic JSON, not live responses.
- Driver behavior was source reviewed against v1.68.0, not compiled or exercised through CSI. Specific cloud constraints and pricing must be checked by the operator.
- Old overlap article commands were not revalidated. The independent final content and evidence review remains pending.
- Five GitHub HTML citation pages temporarily returned503; equivalent pinned raw files verified.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `c3bcb617856ce0b5df158d64328c32ac441b964c203eff5cb819923d4b29d133`
