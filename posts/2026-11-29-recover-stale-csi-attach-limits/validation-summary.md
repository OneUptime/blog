# Validation review

Status: validated

Post type: technical tutorial

Technologies: Kubernetes, CSI, Storage, Troubleshooting

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/storage/v1/types.go
- https://v1-36.docs.kubernetes.io/docs/concepts/storage/storage-limits/
- https://github.com/kubernetes-csi/external-attacher/blob/v4.12.0/pkg/controller/csi_handler.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/volume/csi/csi_plugin.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/kubelet/volumemanager/volume_manager.go
- https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/kubelet/kubelet.go
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_patch/
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/volumemanager/volume_manager.go
- https://raw.githubusercontent.com/kubernetes-csi/external-attacher/v4.12.0/pkg/features/features.go
- https://raw.githubusercontent.com/kubernetes-csi/external-attacher/v4.12.0/pkg/controller/csi_handler.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/staging/src/k8s.io/api/storage/v1/types.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/volume/csi/csi_plugin.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/kubelet/kubelet.go
- https://raw.githubusercontent.com/kubernetes/kubernetes/v1.36.0/pkg/features/kube_features.go

## Review and checks

- {"name": "Exact final shell/jq examples", "result": "passed", "evidence": "[local validation fixture]", "scope": "Sixshellfencesyntaxchecks; actualNODEextractionandexpectedexit1onunassignedPod; refreshperiodnull, count39/0/absent/missingdriver; attachmentdriver+nodefilter, numeric8/text-only/13/missing; snapshot39to27; replacementUID/owner/statusviews. Kubectl acquisition/mutation lines not executed."}
- {"name": "Pinned structured error predicate", "result": "passed", "source": "[local validation fixture]", "evidence": "[local validation fixture]", "scope": "Exact pinnedisResourceExhaustError body compiledinstandaloneGo harnesswithstorageAPIv0.36.0/grpccodes1.79.3; sixnil/absent/message-only/numeric8/0/13cases plus APIrejectsstring8. DoesnotexecuteVerifyExhaustedResourceorNodeGetInfo."}
- {"name": "Exact JSON merge patch", "result": "passed", "evidence": "[local validation fixture]", "harness": "[local validation fixture]", "scope": "NativeJSONMergePatchsetsperiod60, preservesallotherCSIDriverfields; strictGoAPItypeddecode. DoesnotvalidateAPIadmission/featuregate/minimumconstraintatserver."}
- {"name": "Final sources and structure", "result": "passed", "evidence": "[local validation fixture]", "links": "[local validation fixture]", "structure": "[local validation fixture]", "artifacts": "[local validation fixture]", "scope": "PinnedcontrolflowandAPIfields, sourcehashes, exactpredicateextractionandAPImodulematch; metadata/originaltitle/existingtags/READMEonly;7unchangedfences;8articlelinks+kubectldoc200."}
- {"check": "Prior native evidence, freshly verified", "evidence": "[local validation fixture]", "result": "README and55prior artifact hashes match;7exact fences and6fresh Bash syntax checks pass. Read native predicate/patch harness and results; six error-code cases and string-code rejection, merge patch preserving other fields, snapshot queries and unassigned-node guard passed previously. Not rerun without new concern."}
- {"check": "Fresh source revalidation", "result": "Browsed official storage-limit/source docs; freshly downloaded and read pinned CSI VerifyExhaustedResource and predicate, storage types, feature table and attacher gate. CSI SHA e492a6381d22398b64d95f998a1cfc43b8e32dbb4d2f6e5f1b030b4b16185ee7 matches prior. Verified unset period disables both updates, numeric8 required, and refresh failure can still return true."}
- {"check": "Limits", "result": "No live CSI RPC, kubelet lifecycle, cluster request/mutation, attachment or scheduling performed. Native isolated predicate/typed patch and synthetic snapshots do not establish provider capacity."}
- {"name": "Coverage", "result": "passed", "evidence": "root-coverage-00861.json", "details": "Full existing node-specific-storage-limits guide and newREADME read; missing structured stale-limit recovery workflow confirmed."}
- {"name": "Independent exact-source review", "result": "passed", "evidence": "root-sources-00861.json", "details": "Versioned1.36 docs, featuretable, storageAPI, CSIplugin/updater, volume-manager/kubelet andexternal-attacher4.12 inspected. Gateboundaries/configuredperiodforbothpaths/numeric8/failuretiming/refreshfailurevPodfailure areprecise. Count meansuniquevolumetotal,notfreebytes/slots; missingregistrationdistinctfromunboundedcount."}
- {"name": "Exact examples and artifacts", "result": "passed", "evidence": "root-artifact-review-00861.json", "details": "7fences55artifacts15sourcehashes verified; exact6casepredicatebody matchespinnedsource. JSONmergepatchpreservesotherfields; jqfilters/null/zero/missingregistration/snapshot/UIDs verified. All nativecommandsmetexpectedcodes, including intentionalunassignedPodexit1."}
- {"name": "History and scope", "result": "passed", "details": "Fixture sourcepath failure retained; restoredhelper/dependency andattempt02passesunchangedREADME. Eightarticlelinks includesauthor; seven technicalcitations pluskubectldoc200. READMEonly,1139words,scope metadata; live behavior notclaimed."}

## Limitations

- No live CSI RPC, kubelet refresh, API-server mutation/dryrun, attachment, controller replacement or scheduler operation executed.
- The exact low-level error predicate was tested in isolation; the full kubelet lifecycle and update failures were inspected in pinned source, not run.
- Synthetic snapshots verify transformations, not providercapacityaccuracy oractualdeploymentcompatibility.
- Typeddecode/mergepatch doesnotreplaceAPIsemantic/admissionvalidation; minimum10seconds verifiedfrompinnedAPIsource.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `c45fe011e1f8068e0f18a3b511f486082f45fe4b09813a3e0529af96ded04b5b`
