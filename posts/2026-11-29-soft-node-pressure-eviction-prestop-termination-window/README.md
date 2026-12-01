# How to Give Soft Node-Pressure Evictions a Termination Window for preStop Hooks

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Monitoring, Troubleshooting

Description: Configure and verify the separate soft-eviction hold and termination timers so preStop hooks have a realistic shutdown budget.

A Pod can have a carefully written `preStop` hook and still lose its shutdown window during node pressure. The Pod setting alone is insufficient: a soft eviction needs both a threshold hold period and a usable termination budget on the kubelet.

This guide separates those timers and shows how to budget a hook for Kubernetes 1.37.3. It does not promise graceful shutdown during a hard eviction or an OOM kill.

## Separate the two clocks

The [kubelet configuration API](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/) exposes three related settings:

| Setting | Meaning |
| --- | --- |
| `evictionSoft` | The resource condition that starts a soft eviction observation |
| `evictionSoftGracePeriod` | How long that condition must remain satisfied before it can drive eviction |
| `evictionMaxPodGracePeriod` | The maximum termination time, in seconds, for a soft eviction victim |

A two-minute threshold hold is not two minutes for `preStop`. The Pod has not been selected for termination during that initial observation period. The node can already report pressure before the hold period completes.

In the [v1.37.3 eviction manager](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/eviction/eviction_manager.go), the soft eviction override is the smaller of the kubelet maximum and the Pod's `terminationGracePeriodSeconds`, when the latter is present. Set both deliberately. A default zero kubelet maximum does not provide an application shutdown window.

## Give the kubelet a soft eviction budget

This is a configuration fragment to merge into the node provisioning configuration, not a complete replacement for an existing kubelet file:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
mergeDefaultEvictionSettings: true
evictionHard:
  memory.available: "300Mi"
evictionSoft:
  memory.available: "1Gi"
evictionSoftGracePeriod:
  memory.available: "2m"
evictionMaxPodGracePeriod: 45
```

The values are illustrative. Size the gap between the soft and hard thresholds against your node's rate of memory growth and the application's shutdown cost. A workload that consumes the remaining gap in seconds will not gain a reliable 45-second shutdown just because the configuration contains that number.

Preserving the other default hard signals matters when overriding one entry. Use the documented node-image or managed-service configuration mechanism, test on a staging node pool, and verify the effective configuration after rollout:

```bash
node=worker-1
kubectl get --raw "/api/v1/nodes/$node/proxy/configz" |
  jq '.kubeletconfig | {
    evictionHard, evictionSoft, evictionSoftGracePeriod,
    evictionMaxPodGracePeriod, mergeDefaultEvictionSettings
  }'
```

This read requires node-proxy access. A managed service can expose configuration through a different administrative interface. Do not assume editing a local file survives node replacement.

## Budget the hook and application together

For a container image that implements `/app/drain`, a Pod template could contain:

```yaml
spec:
  terminationGracePeriodSeconds: 60
  containers:
    - name: worker
      image: registry.example.com/team/worker:1.0.0
      lifecycle:
        preStop:
          exec:
            command: ["/app/drain", "--timeout-seconds=10"]
```

This is a template fragment, and the image and drain command are application placeholders. The command must actually exist and enforce its own timeout. Its contract should be to stop accepting work, finish a bounded amount of in-flight work, and return. The main process must also handle its configured stop signal, commonly SIGTERM.

The [container lifecycle documentation](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) places the hook inside the termination grace period. In this example, the soft eviction budget is `min(45, 60) = 45` seconds. If the hook takes 10 seconds, approximately 35 seconds remain for the subsequent container stop operation. Runtime work and scheduling delays also consume time; leave margin.

The [runtime implementation](https://github.com/kubernetes/kubernetes/blob/v1.37.3/pkg/kubelet/kuberuntime/kuberuntime_container.go) subtracts hook duration before stopping the container. Avoid a hook that waits indefinitely for the main process to exit while that process is waiting for the stop signal.

| Pod budget | Kubelet soft maximum | Planned hook | Nominal time remaining after hook |
| ---: | ---: | ---: | ---: |
| 60 s | 45 s | 10 s | 35 s |
| 20 s | 45 s | 10 s | 10 s |
| 60 s | 0 s | 10 s | No planned graceful window |

These are planning calculations, not a promise about exact wall-clock completion.

## Recognize paths that do not use this budget

Hard node-pressure eviction takes the immediate path. Kubernetes describes it as providing no graceful termination period; the pinned implementation includes a small immediate shutdown allowance. Do not depend on that implementation detail to complete a hook.

An OOM kill can terminate the process before the kubelet initiates this sequence. A Pod exceeding an ephemeral-storage limit is another distinct eviction path. An API eviction or an ordinary deletion tests Pod termination, but does not prove that the soft-threshold hold and kubelet override are configured correctly. A PodDisruptionBudget does not prevent kubelet node-pressure eviction.

## Verify the whole sequence in staging

First test the application's drain command independently with a bounded workload. Record when it stops accepting new work, when it returns, and when the main process exits after its stop signal. Keep application-level logging of the drain operation; exec hook output is not automatically an application log stream.

Then, on an isolated staging node using the intended configuration, capture the first soft-threshold observation, the eventual eviction reason, hook start and finish, and process termination. Confirm that the event was soft memory pressure rather than a hard threshold, a cgroup OOM, or a manual deletion. Repeat with a Pod budget smaller than the kubelet maximum so the cap is visible.

The YAML and budget examples here were checked offline against the pinned source behavior. No live eviction or hook execution was performed for this guide. In production, monitor interrupted work and forced kills as well as whether the Pod eventually stopped: a clean-looking replacement Pod does not prove its predecessor finished draining.
