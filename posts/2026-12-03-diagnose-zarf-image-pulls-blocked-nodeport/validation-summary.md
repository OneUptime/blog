# Validation Summary: Diagnose Zarf Image Pulls When NodePort Registry Access Is Blocked

## Status
validated

## Post Type
Technical Guide

## Technologies Covered
- Zarf `v1.0.1` (`v1beta1` init package, NodePort mode, registry proxy mode, `zarf-agent` Pod mutation webhook, `zarf tools update-creds registry`)
- Kubernetes (`kube-proxy` `iptables` and `nftables` modes, `NodePort`/`ClusterIP` Services, `EndpointSlice`, `NetworkPolicy`, `kubectl` JSONPath and custom columns)
- Cilium (eBPF `kube-proxy` replacement, `socketLB`, native `hostPort`/`hostIP` behavior, `cilium-dbg`)
- Container runtimes (containerd, CRI-O 1.35+ localhost TLS policy, `crictl`)
- Helm (`zarf-registry` chart rendering for NodePort and proxy+mTLS modes on IPv4 and IPv6-only clusters)
- Air-gapped OneUptime and OpenTelemetry observability stacks

## Sources Consulted
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/cluster/tunnel.go - Verified `ConnectToZarfRegistryEndpoint` (lines 150-199) port-forwarding directly to `svc/zarf-docker-registry:5000` in namespace `zarf` for internal registries.
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/state/state.go - Verified `ZarfInClusterContainerRegistryNodePort` (`31999`), `ZarfInjectorDefaultHostPort` (`5001`), `ZarfRegistryHostPort` (`5000`), `FillInEmptyValues` (lines 465-491), `LocalhostRegistryAddress`, and `zarf-state` JSON field names (`ipFamily`, `registryInfo.registryMode`, `address`, `port`, `mtlsStrategy`, `pullUsername`, `pullPassword`).
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/internal/agent/hooks/pods.go - Verified `mutatePod` (lines 56-139), `/spec/imagePullSecrets` replacement with `private-registry`, `zarf.dev/original-image-<container>` annotations, and `zarf-agent: patched` label.
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/transform/image.go - Verified `ImageTransformHost` (lines 34-51), `ParseImageRef` normalization via `github.com/distribution/reference`, and IEEE CRC32 tag computation (`docker.io/otel/opentelemetry-collector-k8s` -> `2501659613`).
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/feature/feature.go - Verified `RegistryProxy` (`registry-proxy`, enabled by default, Alpha) at lines 234-240 and `Values` (`values`, enabled by default, Beta) at lines 242-249.
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy.go - Verified external registry component skipping (lines 579-584) and `UpdateZarfManagedImageSecrets` reconciliation on internal registry deployment (lines 633-637).
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/pkg/packager/deploy_diagnostics.go - Verified CRI-O 1.35+ bootstrap warning (lines 54-75).
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/cmd/initialize.go - Verified `zarf init` flags (`--registry-mode`, `--registry-port`, `--injector-port`, `--injector-image`, `--values`, `--set-values`, `--registry-url`) and exact `--injector-image` validation error message.
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/cmd/zarf_tools.go - Verified `zarf tools update-creds registry` (lines 318-462) and `zarf tools download-init` defaulting to `v1beta1`.
- https://github.com/zarf-dev/zarf/blob/v1.0.1/src/cmd/package.go - Verified `zarf package inspect manifests --components ... --no-color`.
- https://github.com/zarf-dev/zarf/tree/v1.0.1/packages/init/v1alpha1/zarf-registry/chart/templates - Verified `service.yaml`, `_helpers.tpl` (lines 96-102), `proxy-daemonset.yaml`, `injector-daemonset.yaml`, `deployment.yaml` (`Registry Realm` htpasswd realm), and `pvc.yaml`, and reproduced offline `helm template` renders in NodePort and proxy+mTLS modes (IPv4 and `ipv6Only`).
- https://github.com/zarf-dev/zarf/blob/v1.0.1/packages/init/v1beta1/MIGRATION.md and `packages/init/v1beta1/registry/` (`registry-configmap.yaml`, `registry-base.tpl.yaml`, `registry-values.yaml`, `values.schema.json`, `template-values.yaml`) - Verified `v1beta1` values paths (`registry.proxy.hostNetwork`, `registry.proxy.tolerations`), `registry:3.1.1`, `alpine/socat:1.8.0.3`, and `local-registry-hosting` ConfigMap.
- https://docs.zarf.dev/ref/init-package/ - Verified `#nodeport-mode-default` and `#proxy-mode-alpha` anchors, pause image lookup command (`zarf tools kubectl ... | zarf tools yq ...`), 50-image kubelet status limit, and IPv6 `hostNetwork` behavior.
- https://github.com/zarf-dev/proposals/blob/main/0033-registry-proxy/README.md - Verified ZEP-0033 details on ~32 MiB persistent `zarf-payload-*` ConfigMaps and OpenShift localhost rewriting limitation.
- https://github.com/zarf-dev/zarf/discussions/4761 and Zarf issues #3684, #5325, #5396 - Verified maintainer guidance on `nftables`/CNI NodePort blocks, CRI-O 1.35+ HTTPS bootstrap behavior, and re-init pull-secret reconciliation fix.
- https://kubernetes.io/docs/reference/networking/virtual-ips/ and Kubernetes `v1.33.0` `pkg/proxy/nftables/proxier.go` - Verified `nftables` mode GA in Kubernetes 1.33, `--nodeport-addresses primary`, `--iptables-localhost-nodeports=false`, `iptables_localhost_nodeports_accepted_packets_total`, `KubeProxyNFTablesLocalhostNodePorts` alpha feature gate in Kubernetes 1.37+ with `--nodeport-addresses=primary,localhost`, and `table ip kube-proxy` `nodeport` map/set names.
- https://kubernetes.io/docs/reference/kubectl/jsonpath/ and `kubernetes/client-go` `util/jsonpath/parser.go` - Verified `kubectl -o jsonpath` hyphenated label key parsing (`.metadata.labels.zarf-agent`).
- https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/, `cilium/cilium` `pkg/client/client.go`, and `install/kubernetes/cilium/values.yaml` - Verified `socketLB.enabled`, `127.0.0.1:<nodePort>`, documented loopback `hostIP` `hostPort` limitation, `cilium-dbg service list`, and exact `cilium-dbg status --verbose` output labels (`KubeProxyReplacement`, `Host firewall`, `Socket LB`).
- https://github.com/kubernetes-sigs/cri-tools/blob/master/cmd/crictl/image.go - Verified `crictl pull --creds USERNAME[:PASSWORD]`.
- https://oneuptime.com/docs/en/installation/air-gapped and sibling OneUptime blog posts (`2026-12-03-zarf-registry-crashloopbackoff-amd64-arm64`, `2026-12-03-package-monitoring-helm-release-with-zarf`) - Verified live HTTP 200 URLs and air-gapped component references (PostgreSQL, ClickHouse, Valkey).

## Issues Found
- **Case-sensitive `grep` mismatch for Cilium host firewall status (`README.md` line 188):** `cilium-dbg status --verbose` prints `Host firewall:` (lowercase `f`, per `cilium/cilium` `pkg/client/client.go` line 360), so `grep -E "KubeProxyReplacement|Host Firewall|Socket LB"` silently omitted the host firewall line. Fixed to `grep -E "KubeProxyReplacement|Host firewall|Socket LB"`.
- **Unquoted bracket globbing in `kubectl -o custom-columns` (`README.md` line 375):** `IMAGE:.spec.containers[0].image` was unquoted, causing `zsh` (macOS default shell) to fail with `no matches found: custom-columns=...`. Fixed by single-quoting the format string: `-o 'custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,STATUS:.status.phase,IMAGE:.spec.containers[0].image'`.
- **CLI name consistency in verification scope note (`README.md` line 24):** Updated `cilium` to `cilium-dbg` in the verification scope blockquote to match the `cilium-dbg` commands used in Step 4.

## Review Notes
- Verified all 25 unique external and internal URLs return HTTP 200, including both `#nodeport-mode-default` and `#proxy-mode-alpha` anchors on `docs.zarf.dev`, all pinned Zarf `v1.0.1` GitHub file and line-range links, and both sibling OneUptime blog posts (using absolute `https://oneuptime.com/blog/post/<slug>/view` URLs).
- Verified formatting rules: zero em dashes, every fenced code block has a valid language tag, no unclosed fences, valid heading hierarchy, valid YAML (checked with Ruby `YAML.load_stream`), valid bash syntax (`bash -n`), and valid Mermaid diagram syntax (all special-character labels properly quoted).
- Reproduced offline Helm template renders of Zarf `v1.0.1`'s `zarf-registry` chart (`KUBECONFIG=/dev/null`, Helm v3.12.3) confirming NodePort vs proxy+mTLS (`ClusterIP`, `zarf-registry-proxy`, `zarf-injector`, IPv4 `hostPort` + `hostIP: "127.0.0.1"`, IPv6 `hostNetwork: true` + `dnsPolicy: ClusterFirstWithHostNet`) and verified IEEE CRC32 tag computation (`2501659613`) and `jq` state filters. Live cluster commands (`kubectl`, `crictl`, `curl`, `nft`, `iptables`, `cilium-dbg`, and live `zarf init`) were not run against a cluster, matching the post's explicit verification scope note.
