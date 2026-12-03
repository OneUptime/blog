# Why Ping Is a Poor Test for Kubernetes NetworkPolicy

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: Kubernetes, Network Policies, Networking, Troubleshooting

Description: Understand why ping and application requests can disagree after NetworkPolicy changes, then verify isolation with protocol-specific allowed and denied tests.

You apply a NetworkPolicy, run `ping`, and see packet loss. Then `curl` reaches the same Pod successfully. That does not automatically mean the policy is broken. The requests use different protocols, and native Kubernetes NetworkPolicy does not define a portable ICMP filtering outcome.

The reverse is equally misleading: a successful ping cannot prove that a TCP application is reachable or that a deny rule failed. Test the traffic the policy is intended to control.

## What each probe actually measures

`ping` sends ICMP echo requests. It does not connect to your HTTP, database, or telemetry listener. Its own execution can also fail because the container cannot create the required socket. An `Operation not permitted` error is different evidence from transmitted echo requests receiving no replies. See the [iputils ping documentation](https://github.com/iputils/iputils/blob/master/doc/ping.xml).

Kubernetes defines NetworkPolicy filtering for TCP, UDP, and optionally SCTP. For other protocols, including ICMP, behavior is implementation-dependent under both allow and deny policies. SCTP enforcement requires plugin support. These limits are explicit in [Kubernetes network traffic filtering](https://kubernetes.io/docs/concepts/services-networking/network-policies/#network-traffic-filtering).

```mermaid
flowchart LR
    C["Same client and destination Pod IP"] --> P["ping: ICMP echo"]
    C --> H["HTTP/1.1 request: TCP 8080"]
    P --> I["ICMP behavior depends on implementation"]
    H --> T["Evaluate TCP policy and application response"]
```

| Requirement | Useful probe | What ping cannot establish |
| --- | --- | --- |
| HTTP over TCP | Request a known HTTP endpoint | Listener, TCP policy, or HTTP response |
| DNS over UDP | Send a DNS query and inspect its response | UDP 53 reachability or valid answers |
| DNS over TCP | Repeat the query using TCP | TCP 53 behavior |
| SCTP application | Use an SCTP-capable application client | SCTP association or application exchange |

## Build a small TCP policy test

Use an IPv4 Linux test cluster with NetworkPolicy enforcement and a disposable namespace. Keep these Pods on the ordinary Pod network without mesh injection. Existing cluster-wide policies can still affect the results.

The clients use [Netshoot's diagnostic image](https://github.com/nicolaka/netshoot), which includes curl, ping, and dig. The server uses Python's [HTTP test server](https://docs.python.org/3.13/library/http.server.html), not a production server configuration.

```bash
kubectl create namespace protocol-lab

kubectl -n protocol-lab run web --image=python:3.13-alpine \
  --labels=app=web --command -- \
  python -m http.server 8080 --bind 0.0.0.0 --directory /tmp

kubectl -n protocol-lab run allowed --image=ghcr.io/nicolaka/netshoot:v0.16 \
  --labels=access=allowed --command -- sleep 3600

kubectl -n protocol-lab run denied --image=ghcr.io/nicolaka/netshoot:v0.16 \
  --labels=access=denied --command -- sleep 3600

kubectl -n protocol-lab wait pods --all --for=condition=Ready --timeout=120s
server_ip=$(kubectl -n protocol-lab get pod web -o jsonpath='{.status.podIP}')
```

Establish a baseline from **both** clients:

```bash
probe_http() {
  for client in allowed denied; do
    printf '%s: ' "$client"
    if kubectl -n protocol-lab exec "$client" -- \
      curl --noproxy '*' --http1.1 --connect-timeout 2 --max-time 5 \
      --fail --silent --show-error "http://${server_ip}:8080/" >/dev/null; then
      printf 'HTTP request succeeded\n'
    else
      printf 'HTTP request failed\n'
    fi
  done
}
probe_http
```

Both requests must succeed before continuing. A Pod can become Ready before an application without a readiness probe has finished starting; retry the baseline if necessary and investigate persistent failures.

The test uses a direct numeric Pod IP, disables proxy use, and forces HTTP/1.1 so the intended path is TCP. Timeouts bound each attempt. `--fail` also treats HTTP error responses as failures, so retain stderr and distinguish HTTP errors from connection failures. See the [curl manual](https://curl.se/docs/manpage.html).

## Allow one client and reject the other

Save as `allow-http.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-http
  namespace: protocol-lab
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: allowed
      ports:
        - protocol: TCP
          port: 8080
```

```bash
kubectl apply -f allow-http.yaml
probe_http

kubectl -n protocol-lab exec allowed -- ping -n -c 2 -W 2 "$server_ip"
kubectl -n protocol-lab exec denied -- ping -n -c 2 -W 2 "$server_ip"
```

After policy convergence, HTTP should succeed from `allowed` and fail from `denied`. The ping results may differ between implementations; neither client has a portable expected ping result from this native policy.

| HTTP observation after policy | Meaning |
| --- | --- |
| Allowed succeeds; denied fails | Supports the intended TCP boundary |
| Both succeed | Check enforcement, labels, and additional allow policies |
| Both fail | Check the listener, connectivity, and policies on both ends |
| Ping succeeds or fails | Does not decide whether the TCP rule works |

These are expected outcomes, not recorded cluster results. Use fresh requests after convergence and consult network-agent verdicts before attributing a timeout to a specific rule.

The lab leaves client egress unrestricted. In production, an isolated client's egress must also permit the connection. Other native policies can add permissions because allows are combined; a restrictive rule cannot cancel another policy's broad allow. See [Kubernetes policy isolation](https://kubernetes.io/docs/concepts/services-networking/network-policies/#the-two-sorts-of-pod-isolation).

```mermaid
flowchart TD
    A["Record source, destination, protocol, and port"] --> B["Confirm listener and baseline request"]
    B --> C["Apply intended policy and allow convergence"]
    C --> D["Send fresh request from allowed client"]
    D --> E["Repeat from denied client"]
    E --> F["Compare results with network-agent verdicts"]
    F --> G["Evaluate the application protocol boundary"]
```

## Use matching probes for UDP and SCTP

For DNS, check UDP and TCP separately against the resolver the workload actually uses. The following commands read the first configured resolver from the lab client. Replace the query's cluster domain if yours is not `cluster.local`:

```bash
resolver_ip=$(kubectl -n protocol-lab exec allowed -- \
  awk '/^nameserver/ {print $2; exit}' /etc/resolv.conf)

kubectl -n protocol-lab exec allowed -- \
  dig -r "@$resolver_ip" kubernetes.default.svc.cluster.local. A \
  +notcp +ignore +time=2 +tries=1

kubectl -n protocol-lab exec allowed -- \
  dig -r "@$resolver_ip" kubernetes.default.svc.cluster.local. A \
  +tcp +time=2 +tries=1
```

Inspect the DNS status, answer, and responding server. `+ignore` prevents a truncated UDP answer from triggering a TCP retry, keeping the first test specific to UDP. A response such as `SERVFAIL` shows an exchange occurred but does not establish successful name resolution. See the [BIND dig manual](https://bind9.readthedocs.io/en/stable/manpages.html#dig-dns-lookup-utility).

These DNS commands illustrate protocol-specific probes; the HTTP ingress policy above does not restrict DNS. For an actual DNS policy, repeat the same allowed-versus-denied test around that policy. Avoid treating a UDP send with no response as proof of reachability.

For SCTP, verify platform and network-plugin support, then exercise a real association and application exchange with an SCTP-capable client. TCP success cannot substitute for this check. Kubernetes documents additional SCTP considerations in [Protocols for Services](https://kubernetes.io/docs/reference/networking/service-protocols/#protocol-sctp).

## When ICMP control is itself the requirement

Native `NetworkPolicyPort.protocol` accepts TCP, UDP, and SCTP; adding `protocol: ICMP` is not a valid native rule. Check the [NetworkPolicy API](https://kubernetes.io/docs/reference/kubernetes-api/networking/network-policy-v1/#NetworkPolicyPort).

Use your implementation's documented ICMP controls when needed. For example, [Calico's own policy API](https://docs.tigera.io/calico/latest/reference/resources/networkpolicy#rule) supports ICMP protocol and type/code matches. Keep that separate from the HTTP acceptance test. For IPv6, avoid blanket ICMPv6 blocking: essential control messages support functions such as path MTU discovery. [RFC 4890](https://www.rfc-editor.org/rfc/rfc4890) explains the filtering considerations.

Clean up the disposable resources:

```bash
kubectl delete namespace protocol-lab
```

Keep a test record that names the protocol, port, source identity, destination, and expected result. That makes a policy change reviewable without relying on whether ping happened to answer.
