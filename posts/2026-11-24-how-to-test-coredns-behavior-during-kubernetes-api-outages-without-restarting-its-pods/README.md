# How to Test CoreDNS Behavior During Kubernetes API Outages Without Restarting Its Pods

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, Troubleshooting

Description: Test a synchronized CoreDNS replica through an API interruption, distinguish watched objects from DNS response caching, and verify recovery without replacing the process.

Restarting CoreDNS while the Kubernetes API is unavailable tests a cold start. It does not tell you what a replica that already synchronized its Kubernetes objects can keep serving. To measure that behavior, preserve the process, interrupt its API connection, and compare existing records with changes it has not received.

## Separate the two kinds of cached state

The Kubernetes plugin maintains local indexes populated by API watches. In the [CoreDNS v1.14.7 controller](https://github.com/coredns/coredns/blob/v1.14.7/plugin/kubernetes/controller.go), Service and EndpointSlice lookups read those indexes. The separate `cache` plugin stores DNS responses with its own expiration and stale-serving settings. A DNS TTL expiring therefore does not, by itself, mean the Kubernetes object disappeared from memory. [Response-cache behavior](https://coredns.io/plugins/cache/).

Also distinguish an interrupted watch from initial synchronization. At startup, the Kubernetes plugin normally waits up to five seconds for synchronization and can then return `SERVFAIL` for unsynchronized records. Its readiness signal is synchronization-based; it is not an ongoing proof that every API update has arrived. [Kubernetes plugin startup](https://coredns.io/plugins/kubernetes/#startup) and [readiness implementation](https://github.com/coredns/coredns/blob/v1.14.7/plugin/kubernetes/ready.go).

## Prepare a separate canary

Use a staging namespace such as `dns-outage` and a dedicated CoreDNS canary that production DNS Services do not select. Give it the same image version, Kubernetes plugin options, API identity, and watched namespaces as the deployment under investigation. Keep an administrative API connection outside the fault path.

For the first experiment, omit the DNS `cache` plugin from the canary **before starting it**. This isolates watched-object behavior. A later experiment can start another canary with the production cache settings. Do not edit or reload its Corefile during either observation window.

Wait for initial synchronization and successful baseline queries. Record the exact process identity, replacing the example Pod name:

```bash
NS=dns-outage
POD=coredns-canary-example

kubectl -n "$NS" get pod "$POD" -o json > before.json
jq '{uid: .metadata.uid,
     containers: [.status.containerStatuses[]? |
       {name, containerID, restartCount, startedAt: .state.running.startedAt}]}' \
  before.json

DNS_IP=$(jq -r '.status.podIP' before.json)
```

Start the diagnostic client before the fault as well. Copy the recorded `DNS_IP` into its shell. From a client that can reach the canary Pod IP, use `dig` against that address directly, bypassing the ordinary DNS Service and NodeLocal DNSCache path. Substitute your cluster domain:

```bash
dig @"$DNS_IP" kubernetes.default.svc.cluster.local. A \
  +time=1 +tries=1 +noall +comments +answer
```

Keep response codes, answers, and TTLs. `dig +short` would hide useful distinctions such as `NXDOMAIN` versus `SERVFAIL`. These output and timeout options are documented in the [BIND dig reference](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility).

## Interrupt the API path and prove it happened

Use your staging network fault mechanism to interrupt only the canary's API access. For a NetworkPolicy-capable CNI, this illustrative policy restricts the labeled canary's outbound connections to a specific external DNS resolver. This variant assumes ordinary Pod networking and an API endpoint on another node. Replace the resolver address and ensure only the canary carries this label:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-outage-test
  namespace: dns-outage
spec:
  podSelector:
    matchLabels:
      dns-outage-test: "true"
  policyTypes: [Egress]
  egress:
    - to:
        - ipBlock:
            cidr: 10.0.0.53/32
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

Apply the adapted file with `kubectl apply -f api-outage-test.yaml`. Keep inbound diagnostic DNS access available. NetworkPolicies require enforcement support and combine additively: another policy can still allow API traffic. Node-local and Service translation behavior also matters. [NetworkPolicy semantics](https://kubernetes.io/docs/concepts/services-networking/network-policies/).

Crucially, blocking a **new** connection does not prove an existing API watch stopped. Confirm interruption through canary reflector errors and network/flow evidence. If an established watch survives, use the CNI's tested connection-disruption mechanism or a fault proxy installed before the canary started. Do not claim an outage result while watch updates still arrive, and do not restart CoreDNS to force the result.

## Compare old data with an unseen change

Once the interruption is confirmed, repeat the baseline query directly against the same Pod. Then, through the unaffected administrative path, create a uniquely named test Service in a namespace the canary watches. For example, save and apply this manifest, choosing a name absent before the test:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-outage-probe
  namespace: dns-outage
spec:
  type: ExternalName
  externalName: target.example.net
```

Query `api-outage-probe.dns-outage.svc.cluster.local.` with type `CNAME`. An ExternalName Service supplies a CNAME without needing backend Pods. [Service DNS behavior](https://kubernetes.io/docs/concepts/services-networking/service/#externalname).

| Observation | What it suggests |
| --- | --- |
| Existing record resolves; new Service does not | Previously synchronized objects remain usable, but changes are not arriving |
| Both resolve | The watch may still work; verify the fault and query destination |
| Both fail | Investigate DNS transport, process state, and whether initial synchronization completed |

These are investigation leads, not guaranteed outcomes for every plugin configuration. With response caching enabled, repeat beyond the configured cache windows and account for `serve_stale`; a warm DNS answer alone cannot establish object-store behavior.

## Restore the same process

Remove the test policy with `kubectl -n dns-outage delete networkpolicy api-outage-test`, or undo the fault mechanism actually used. Confirm API-watch errors stop and the new CNAME appears. Capture the Pod again and compare its UID, container IDs, start times, and restart counts with `before.json`. A replacement or restart invalidates the continuity claim.

Finally, remove the test Service and confirm its record disappears after synchronization and any relevant cache window. Record interruption, recovery, and DNS-observation times separately. This produces evidence about continued service and delayed discovery, rather than assuming either that API loss immediately breaks DNS or that a green readiness endpoint guarantees fresh records.
