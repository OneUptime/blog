# How to Diagnose Internal DNS Failures on K3s Hosts Without Upstream Nameservers

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, DNS, Networking, Troubleshooting

Description: Separate host DNS, Pod service discovery, and CoreDNS forwarding when isolated K3s nodes have no usable upstream resolver configuration.

An isolated K3s cluster can resolve Kubernetes Service names without public DNS. It still needs a coherent resolver configuration for internal infrastructure names, such as its registry and API endpoint. Diagnose those paths separately: a host resolver failure and a CoreDNS forwarding failure can produce similar application errors while requiring different repairs.

The examples assume Linux nodes, embedded K3s containerd, and packaged CoreDNS. They use the default cluster domain `cluster.local`; substitute your configured domain and actual internal addresses.

## Identify the client and the name

Start by recording exactly where the failed lookup runs and which name it requests:

| Client and lookup | Resolver path to investigate |
|---|---|
| Host process resolving `registry.site.example` | Host resolver and internal DNS |
| Pod resolving `kubernetes.default.svc.cluster.local` | Pod DNS configuration, kube-dns Service, CoreDNS Kubernetes plugin |
| Pod resolving `registry.site.example` | Pod DNS configuration, CoreDNS forwarding, internal DNS |
| Pod using `dnsPolicy: Default` | Resolver configuration inherited through the kubelet |

Kubernetes [Pod DNS policies](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/) determine which path applies. Host-network Pods need their DNS policy checked too. A host does not automatically use cluster DNS just because K3s runs on it.

## Check host resolution first

On the affected node:

```bash
cat /etc/resolv.conf
cat /run/systemd/resolve/resolv.conf
getent hosts registry.site.example
```

The second file exists only on relevant systemd-resolved installations. If that service manages DNS, inspect `resolvectl status` as well. A missing file or an empty nameserver list is evidence, not a reason to insert a public resolver into an isolated network.

Where DNS tools are installed, compare the configured lookup with a direct query to your intended internal server:

```bash
nslookup registry.site.example 10.20.0.53
ip route get 10.20.0.53
```

Use a server that actually exists on your network. If the direct query fails, investigate that server, routing, and UDP/TCP port 53 access. If it works but the host lookup fails, repair host DNS through the network manager that owns `/etc/resolv.conf`.

Container image pulls occur in the node runtime. Fixing CoreDNS forwarding alone does not repair the host's inability to resolve the registry hostname.

## Discover which resolver file K3s selected

K3s normally examines `/etc/resolv.conf` and `/run/systemd/resolve/resolv.conf` for a usable file. Loopback stub addresses such as `127.0.0.53` are unsuitable when copied into ordinary Pod network namespaces. If no usable candidate is found, current K3s generates a resolver file with public Google nameservers and logs a warning. Those nameservers may be unreachable inside your air gap. See the [K3s DNS configuration reference](https://docs.k3s.io/advanced#configuring-dns-resolution).

Inspect the service journal and, with the default data directory, any generated resolver file:

```bash
sudo journalctl -u k3s -b --no-pager
sudo cat /var/lib/rancher/k3s/agent/etc/resolv.conf
```

Use `k3s-agent` on workers. The generated file may not exist when another file was selected. Inspect the effective K3s configuration for `resolv-conf`, including command-line arguments and configuration drop-ins.

The [resolver-selection source](https://github.com/k3s-io/k3s/blob/main/pkg/agent/config/config.go) requires a candidate to contain a valid nameserver. An explicitly supplied `resolv-conf` path bypasses that selection check, so a custom path is not proof that its contents are usable.

## Provide an internal resolver deliberately

If `10.20.0.53` is your reachable internal DNS service, create a dedicated resolver file with content such as:

```text
# /etc/rancher/k3s/resolv.conf
nameserver 10.20.0.53
search site.example
```

Merge this setting into each relevant node's existing K3s configuration:

```yaml
# /etc/rancher/k3s/config.yaml
resolv-conf: /etc/rancher/k3s/resolv.conf
```

This configures the kubelet's resolver input; it does not rewrite the host resolver. Configure host DNS separately for host processes. Restart the correct K3s service during normal maintenance, then recreate affected Pods through their controllers so their DNS settings can be regenerated. Refresh CoreDNS Pods after the node resolver changes are ready, preserving DNS availability during the rollout.

If the site has no DNS server at all, decide how infrastructure names will be served: provide an internal authoritative resolver, or maintain an explicitly reviewed CoreDNS configuration for the zones you own. Kubernetes Service records come from the [CoreDNS Kubernetes plugin](https://coredns.io/plugins/kubernetes/) and do not require public recursion. Keep that plugin and its API access intact.

Do not point CoreDNS's upstream back at its own Service IP. Also do not empty a resolver file while leaving `forward . /etc/resolv.conf` dependent on it. The [forward plugin](https://coredns.io/plugins/forward/) needs upstream destinations, and the [loop plugin](https://coredns.io/plugins/loop/) can terminate CoreDNS when forwarding loops are detected.

## Test cluster records and forwarded records separately

Use an existing diagnostic Pod with `nslookup` already available offline; these commands assume it is named `dnscheck` in `default`:

```bash
kubectl -n default exec dnscheck -- cat /etc/resolv.conf
kubectl -n default exec dnscheck -- nslookup kubernetes.default.svc.cluster.local
kubectl -n default exec dnscheck -- nslookup registry.site.example
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
kubectl -n kube-system get service kube-dns
kubectl -n kube-system get endpointslices -l kubernetes.io/service-name=kube-dns
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=100
```

If cluster records work while the registry name fails, focus on forwarding and internal-zone data. If both fail, check Pod policy, the DNS Service and endpoints, CoreDNS health, and service routing. The [Kubernetes DNS troubleshooting guide](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/) provides that sequence.

Repeat the tests on each relevant node after restart. The useful success criteria are internal host lookups, cluster Service discovery, and required internal-zone resolution. Public-domain resolution is optional in an intentionally isolated deployment.
