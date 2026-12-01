# How to Stage a DaemonSet First Install Across Node Cohorts Without an API Server Surge

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, DaemonSet, Observability

Description: Introduce a new node agent in controlled cohorts by expanding DaemonSet node eligibility and checking API load, readiness, and telemetry delivery between cohorts.

Installing a new DaemonSet across hundreds of nodes can start hundreds of agents, each initializing watches, listing resources, pulling images, and opening telemetry connections. A small rolling-update budget does not make that first installation a one-node-at-a-time deployment.

For a new optional agent, stage the installation by controlling which nodes are eligible. Start with a small cohort, observe its actual startup load, and expand deliberately. This limits simultaneous starts; it does not guarantee that one badly configured agent cannot overload an API.

## Separate first installation from rolling updates

`maxUnavailable` and `maxSurge` describe replacement behavior during a [DaemonSet rolling update](https://kubernetes.io/docs/tasks/manage-daemon/update-daemon-set/). On first installation there are no existing agent Pods to replace. The controller creates Pods for eligible nodes.

The [DaemonSet documentation](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#running-pods-on-select-nodes) provides the useful control: `nodeSelector` or node affinity in the Pod template determines node eligibility.

Use this approach when introducing a new monitoring or log agent. Do not retrofit a restrictive selector onto an essential networking or storage DaemonSet without its documented maintenance procedure; changing eligibility can remove Pods from nodes that no longer match.

## Add a dedicated installation gate

Choose a label key your team owns. Add it alongside any existing architecture, operating-system, or pool restrictions in the new DaemonSet manifest:

```yaml
# Fragment under the DaemonSet's spec.
template:
  spec:
    nodeSelector:
      kubernetes.io/os: linux
      observability.example.com/agent-enabled: "true"
```

This is a fragment to merge into the tested agent manifest, not a complete DaemonSet. Preserve its container, RBAC, mounts, resources, security settings, and existing affinity requirements.

Before applying it, inspect whether the gate label is already present:

```bash
kubectl get nodes -L observability.example.com/agent-enabled
kubectl get nodes \
  -l observability.example.com/agent-enabled=true -o name
```

If no nodes match, a desired count of zero is expected. Apply the new agent configuration through the normal deployment workflow, then verify its stored selector before enabling nodes.

## Enable the first cohort

Pick representative nodes that can tolerate the new agent's startup work. Include different relevant node pools over successive cohorts rather than starting with every node in one critical pool.

```bash
kubectl label node worker-a worker-b \
  observability.example.com/agent-enabled=true
```

Replace those example names with reviewed nodes. Avoid `--all`; the point is to make each expansion explicit. Label changes cause the DaemonSet controller to create Pods on newly eligible nodes.

Inspect placement and controller status:

```bash
kubectl get daemonset telemetry-agent -n monitoring -o wide
kubectl get pods -n monitoring -l app=telemetry-agent -o wide
kubectl get daemonset telemetry-agent -n monitoring -o json |
  jq '.status | {
    desiredNumberScheduled, currentNumberScheduled,
    numberReady, numberAvailable, numberMisscheduled
  }'
```

Use the actual Pod selector from your manifest. Confirm that Pods belong to this DaemonSet when labels are shared with other resources. After enabling `worker-a` and `worker-b`, wait until this DaemonSet owns a Pod on **both** expected nodes, its desired count reflects the eligible cohort, and both Pods are available and delivering telemetry. Status updates can lag the label change: stale `desired=0` and `available=0` must not pass the cohort gate. Compare the node inventory on every expansion, not only at the end.

## Wait for useful readiness and stable load

A Running Pod is not sufficient. Verify that the agent has initialized its metadata cache, can export telemetry, and has not entered a retry loop. Use a readiness check that reflects the product's supported startup behavior, then verify actual records from each enabled node in the backend.

Watch API request rates, latency, throttling responses, and agent errors during startup. Also inspect registry load, node CPU and memory, and destination ingestion pressure. A large initial resource list or reconnect loop can cause more load than the steady-state agent.

Record how long the cohort takes to settle. If API errors or latency rise materially, stop adding nodes and investigate the agent's watch scope, startup behavior, and documented client rate controls. Do not repeatedly restart all enabled agents while diagnosing the initial burst.

## Expand without changing the template

Once the first cohort passes, label the next reviewed set of nodes with the same value. Keeping the Pod template fixed avoids coupling cohort expansion to a separate rollout of already healthy agents.

Increase cohort size only when measured capacity supports it. If one node fails, inspect its Pod events and agent logs before enabling many similar nodes. Pause expansion by withholding labels from additional nodes; removing a label from an already enabled node can cause its agent Pod to be deleted.

At completion, reconcile the intended node inventory against the enabled label and running agents. Decide how newly provisioned nodes receive the label. Keeping the gate requires your provisioning workflow to manage it; removing the selector can immediately enroll every remaining eligible node.

Document the final ownership of that label and retain a staged procedure for future large expansions. A deliberate eligibility gate turns the first installation into a measurable series of changes instead of assuming that rolling-update settings constrain startup across the entire cluster.
