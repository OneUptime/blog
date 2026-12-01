# How to Prefer Same-Node Service Endpoints with `trafficDistribution` Without Assuming Guaranteed Locality

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, Networking, Service, Performance

Description: Configure PreferSameNode Service routing, inspect EndpointSlice hints, and test node, zone, and cluster fallback without treating a preference as a locality guarantee.

A client and a backend can share a Kubernetes node while their Service traffic still travels to a backend elsewhere. Setting `spec.trafficDistribution: PreferSameNode` lets the Service prefer the nearby backend while retaining other destinations when that preference cannot be used.

This guide targets Kubernetes 1.36 with the standard EndpointSlice controller and kube-proxy. `PreferSameNode` became stable in 1.35; its `PreferSameTrafficDistribution` feature gate is locked on in 1.36. If your networking implementation replaces kube-proxy, check that implementation's support before relying on the field. An API server accepting a Service does not establish that the traffic path implements its preferences. See the [Kubernetes 1.36 feature definitions](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/features/kube_features.go).

## Choose the behavior you need

For ordinary ready endpoints, the intended preference order is:

| Available destination | Preference |
| --- | --- |
| Usable endpoints on the client's node | Same node |
| No usable same-node choice, but a usable same-zone choice | Same zone |
| Neither local preference can be used | Cluster-wide endpoints |

The [Service routing documentation](https://v1-36.docs.kubernetes.io/docs/reference/networking/virtual-ips/#traffic-distribution-control) describes this fallback. It is useful for caches and internal APIs that benefit from fewer network hops but must remain reachable when a node has no backend.

`internalTrafficPolicy: Local` has different consequences: internal Service traffic cannot use another node's endpoints, as defined by the [Service API](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/api/core/v1/types.go). It takes precedence over `trafficDistribution` for internal traffic, so adding `PreferSameNode` does not give a `Local` Service remote fallback. Similarly, `externalTrafficPolicy: Local` takes precedence for external traffic. The example below uses internal traffic to a ClusterIP Service and explicitly sets the internal policy to `Cluster`.

## Add a Service over your existing backends

Assume your application has ready Pods in the `default` namespace with the label `app: catalog-api`, serving HTTP on port 8080. Adjust these values to your application. This Service does not create or reposition those Pods.

Save this as `catalog-locality.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: catalog-locality
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: catalog-api
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
  internalTrafficPolicy: Cluster
  trafficDistribution: PreferSameNode
  sessionAffinity: None
```

Use a separate Service name for the initial test so that you can direct test clients to it deliberately. Before applying it, ask the API server to validate the object and check that the preference survives in its response:

```bash
kubectl apply --dry-run=server -f catalog-locality.yaml -o json |
  jq -e '.spec.trafficDistribution == "PreferSameNode"
    and .spec.internalTrafficPolicy == "Cluster"'
```

Then apply it and inspect the stored configuration:

```bash
kubectl apply -f catalog-locality.yaml
kubectl get service catalog-locality -n default -o json |
  jq '{trafficDistribution: .spec.trafficDistribution,
       internalTrafficPolicy: .spec.internalTrafficPolicy,
       sessionAffinity: .spec.sessionAffinity,
       topologyMode: .metadata.annotations["service.kubernetes.io/topology-mode"],
       legacyHints: .metadata.annotations["service.kubernetes.io/topology-aware-hints"]}'
```

Expect `PreferSameNode`, `Cluster`, and `None`; the annotation values should be absent or `null` for this new Service. When adapting an existing Service, review its annotations too. `service.kubernetes.io/topology-mode: Auto` takes precedence over `trafficDistribution` and invokes the older zone-routing heuristic. Remove that configuration from the manifest or other source that manages the Service when switching to this workflow. Also check for the older `service.kubernetes.io/topology-aware-hints` annotation.

`sessionAffinity: None` keeps this experiment from depending on a client-IP affinity setting. It does not make every HTTP request a new load-balancing decision: clients can reuse an existing TCP connection.

## Inspect the hints that reach the proxy

First identify the client node and the backend placement. These commands assume you already have a client Pod named `traffic-client` in `default`:

```bash
kubectl get pod traffic-client -n default -o wide
kubectl get pods -n default -l app=catalog-api -o wide
kubectl get nodes -L topology.kubernetes.io/zone
```

Node zone labels must describe the real topology for zone fallback to be meaningful. Next, inspect all EndpointSlices for this Service:

```bash
kubectl get endpointslices -n default \
  -l kubernetes.io/service-name=catalog-locality -o json |
  jq -r '.items[] | .metadata.name as $slice | .endpoints[] |
    [$slice,
     (.addresses | join(",")),
     (.nodeName // "-"),
     (.zone // "-"),
     (if .conditions.ready == null then "unset" else (.conditions.ready | tostring) end),
     ([.hints.forNodes[]?.name] | join(",")),
     ([.hints.forZones[]?.name] | join(","))] | @tsv'
```

The columns are slice name, addresses, endpoint node, endpoint zone, readiness, node hints, and zone hints. A ready endpoint on `worker-a` in `zone-a` would normally have `worker-a` in `hints.forNodes` and `zone-a` in `hints.forZones`. These are routing inputs, not request counters.

The [1.36 EndpointSlice implementation](https://github.com/kubernetes/kubernetes/blob/v1.36.0/staging/src/k8s.io/endpointslice/trafficdist/trafficdist.go) generates node hints from endpoint `nodeName` and zone hints from endpoint `zone`. Missing location information therefore matters. Let the controller reconcile its own slices; manually adding hints to controller-managed EndpointSlices is not a durable fix.

There is another reason not to infer guaranteed locality from a local Pod's existence. In the [1.36 kube-proxy implementation](https://github.com/kubernetes/kubernetes/blob/v1.36.0/pkg/proxy/topology.go), same-node filtering requires **every ready endpoint in the set being considered to have a node hint**, plus at least one hint for the current node. If that fails, kube-proxy tries zone hints with the corresponding completeness and local-zone checks. If those fail too, it uses the cluster-wide set.

For example, one ready endpoint missing a node hint can prevent same-node filtering even when another endpoint is on the client's node. Looking at one attractive EndpointSlice entry is insufficient; examine the relevant endpoint set and allow controller and proxy updates to propagate.

## Verify actual requests and fallback

For the traffic test, use a client Pod that has `sh` and `curl`, and a backend endpoint that identifies the serving Pod in its response or access logs. The following sends 20 requests to `/`; change the path if your application exposes identity elsewhere:

```bash
kubectl exec -n default traffic-client -- sh -c '
  i=0
  while [ "$i" -lt 20 ]; do
    curl --noproxy "*" --http1.1 -fsS --max-time 5 \
      -H "Connection: close" http://catalog-locality.default.svc.cluster.local/ || exit $?
    printf "\n"
    i=$((i + 1))
  done
'
```

Each iteration starts a new curl process, avoiding reuse of the preceding process's connection. Use your cluster's DNS suffix if it differs from `cluster.local`. A service mesh can add its own routing behavior, so account for that when interpreting results.

Map each reported backend Pod to its node using the placement listing. A successful response alone proves reachability, not locality. Exercise these situations in a test environment, waiting for EndpointSlice and proxy convergence between changes:

1. Put the client on a node with a ready backend. With complete applicable hints, new connections should favor that node's endpoints.
2. Use a client node with no ready backend but with ready backends elsewhere in the same zone. Verify that requests still succeed through the zone fallback.
3. Use a client in a zone with no ready backend, while ready backends exist elsewhere. Verify cluster-wide fallback.

You need enough nodes and zones to exercise all three cases. Do not claim a tested zone fallback from a single-zone cluster. Prefer moving test clients or using an isolated backend workload over disrupting production replicas just to create a missing-local-endpoint case.

If traffic crosses nodes unexpectedly, check the stored policy and annotations first, then endpoint readiness and hint completeness, then the actual proxy implementation and version. Also confirm that requests use this Service's ClusterIP path rather than direct Pod addresses, an ingress, or another Service.

## Watch capacity as well as locality

Same-node preference can concentrate many local clients on one backend while remote backends remain lightly used. It does not promise to spill traffic to another node when a local backend becomes slow or busy. [Kubernetes documents endpoint overload as a tradeoff](https://v1-36.docs.kubernetes.io/docs/reference/networking/virtual-ips/#considerations-for-using-traffic-distribution-control) of topology preferences.

Measure per-backend request rate, latency, errors, and resource saturation alongside the fraction of traffic that stays on-node. Adjust replica placement and capacity if local endpoints become bottlenecks. Keep remote paths functional and test their capacity: fallback preserves a routing option, not spare compute or a latency guarantee.
