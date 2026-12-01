# How to Reimport Pruned K3s Images When an Unchanged Air-Gap Archive Is Skipped

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Air-Gapped, Troubleshooting

Description: Recover missing K3s images after pruning by distinguishing archive cache state from containerd inventory and forcing a verified offline reimport.

An air-gap archive can be on disk while the images it contains are missing from containerd. When conditional imports are enabled, restarting K3s may not repair that gap: the archive still has the same size and modification time, so it is skipped. A replacement Pod then reports an image pull failure even though the original Pod ran successfully.

Use this procedure on Linux nodes running K3s with embedded containerd. The paths below assume the default data directory and a systemd server service named `k3s`. Use `k3s-agent` on a worker and adjust custom data paths before running recovery commands.

## Confirm the failing node and image reference

Start from the Pod, because local image state belongs to the node on which it is scheduled:

```bash
kubectl -n production get pod payments-0 -o wide
kubectl -n production describe pod payments-0
```

Replace the example namespace and Pod. Record the exact image string, node name, pull policy, and event message. `ErrImageNeverPull` points to a missing local image under `Never`; `ImagePullBackOff` means an attempted pull is failing. A TLS or authentication failure against a reachable private registry is a different problem.

On the reported node, inspect both the archive and runtime:

```bash
sudo k3s --version
sudo ls -la /var/lib/rancher/k3s/agent/images/
sudo cat /var/lib/rancher/k3s/agent/images/.cache.json
sudo k3s ctr --namespace k8s.io images list
sudo k3s crictl images
```

A missing `.cache.json` is useful evidence too: persistent conditional imports may not be enabled. Confirm that the archived release and CPU architecture match the affected node, and that an application image actually belongs to this archive. K3s system bundles do not automatically include your application releases.

The [K3s import documentation](https://docs.k3s.io/add-ons/import-images) explicitly warns that the cache cannot guarantee image availability after pruning. It tracks processed files; it does not replace a runtime inventory.

## Reimport through K3s with a clean cache

For a predictable recovery that also runs K3s's normal image labeling and registry retagging, rebuild its import cache. Schedule the service interruption using your cluster's availability procedure. Work on one node at a time and retain server quorum.

```bash
# Run on the affected node during its maintenance window.
set -euo pipefail
service=k3s
images_dir=/var/lib/rancher/k3s/agent/images
sudo systemctl stop "$service"
sudo cp "$images_dir/.cache.json" /var/tmp/k3s-image-cache-before-recovery.json
sudo truncate -s 0 "$images_dir/.cache.json"
sudo systemctl start "$service"
sudo journalctl -u "$service" --since '10 minutes ago' --no-pager
```

This example assumes the cache file exists. Stop before truncating so the running watcher cannot overwrite the reset with its in-memory state. Keep all necessary archives in place. Emptying the cache requests processing of all archived images at the next start, so expect the original import delay.

If a command fails after the stop, investigate it and explicitly restore service operation when ready; the script deliberately stops at the error. A successful `systemctl start` alone is not proof that every archive imported. Inspect completion messages and errors, then check the specific missing reference again.

## Restore a specific archive without restarting

An explicit `ctr` import bypasses the cache decision. For a verified, uncompressed Docker or OCI image archive containing the node's platform:

```bash
sudo k3s ctr --namespace k8s.io images import /var/tmp/payments-2.4.1.tar
sudo k3s ctr --namespace k8s.io images list
sudo k3s crictl images
```

Use the bundled `k3s ctr` so the command targets K3s's containerd socket. An arbitrary system `ctr` may connect to another daemon. The [containerd import implementation](https://github.com/containerd/containerd/blob/v2.0.5/cmd/ctr/commands/images/import.go) supports Docker and OCI archives and platform selection. Check your embedded version's `images import --help` before using additional flags or compressed input.

Direct imports do not execute K3s's extra-registry retagging and pinning logic. If your deployment depends on those transformations, use the normal K3s import path or verify the resulting aliases explicitly. See the [K3s import pipeline](https://github.com/k3s-io/k3s/blob/main/pkg/agent/containerd/containerd.go).

## Do not assume touching the archive is sufficient

The documentation lists changing the archive timestamp as another trigger. However, the [v1.35.1+k3s1 watcher](https://github.com/k3s-io/k3s/blob/v1.35.1%2Bk3s1/pkg/agent/containerd/watcher.go) requires both a different size and a newer modification time in its change predicate. A same-size `touch` therefore does not satisfy that implementation. Newer code differs; use the source for your exact release when diagnosing this behavior.

Finally, wait for the failed workload to retry and confirm its new container starts on the intended node. Under [Kubernetes image pull policies](https://kubernetes.io/docs/concepts/containers/images/), `Always` still requires registry resolution; preloading alone does not remove that dependency. Preserve the approved workload policy and provide the required internal registry or an explicitly reviewed offline policy.

Repeat image verification on every eligible destination node. Recovery on one worker does not make the same image available elsewhere, and another prune can recreate the problem unless image coverage becomes part of your maintenance checks.
