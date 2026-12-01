# How to Provide a Default Route for K3s Nodes on an Isolated Network

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: k3s, Kubernetes, Air-Gapped, Networking, Troubleshooting

Description: Give isolated K3s nodes a suitable default route while preserving internal traffic paths, selecting the correct node address, and keeping internet access disabled.

A node can communicate with neighbors on its local subnet and still lack a default route. That can matter to K3s even when the cluster is intentionally disconnected from the internet. The route supports node address detection and service routing; it does not have to provide internet connectivity.

This guide assumes Linux, IPv4, and the standard K3s networking arrangement with kube-proxy and Flannel. Custom CNIs, disabled kube-proxy, dual-stack clusters, and policy routing require checking their own routing requirements as well.

## Establish the current routing state

Inspect the node before changing anything:

```bash
ip -4 address show
ip -4 route show
ip -4 route show default
ip rule show
```

Use a console or other recovery path for route changes. Record the management interface and routes to the API server, peer nodes, internal DNS, and registry. A working SSH session only proves that its current peer is reachable.

For example, if the server and internal DNS are at `10.20.0.10` and `10.20.0.53`:

```bash
ip -4 route get 10.20.0.10
ip -4 route get 10.20.0.53
```

Substitute real internal addresses. `ip route get` shows the route selected for a destination without sending an application request. The [iproute2 route manual](https://man7.org/linux/man-pages/man8/ip-route.8.html) describes the lookup and route attributes. In networks using multiple routing tables, inspect the tables referenced by `ip rule`; looking only at the main table can miss the effective route.

## Prefer an appropriate internal gateway

If the network already has a router that should receive otherwise unmatched traffic, configure it through the host's network manager. A default route to that router can coexist with an internet-denying firewall and no upstream internet route.

For a temporary example on a node whose connected subnet is `10.20.0.0/24`:

```bash
sudo ip -4 route add default via 10.20.0.1 dev enp1s0 metric 1000
```

Use this only when `10.20.0.1` is the intended reachable gateway and `enp1s0` is the correct interface. Choose a metric consistent with the host's routing policy. Do not replace an existing default route merely to match an example, and do not infer internet isolation from a high metric.

Internet access is a property of the entire forwarding path and policy. A default route is simply the fallback lookup for destinations without a more specific matching route.

## Use the documented dummy-interface fallback when no gateway exists

The [K3s air-gap guide](https://docs.k3s.io/installation/airgap) documents a dummy-interface route for nodes that have no usable default gateway. It supplies a route without providing a real upstream path:

```bash
sudo ip link add dummy0 type dummy
sudo ip link set dummy0 up
sudo ip address add 203.0.113.254/31 dev dummy0
sudo ip route add default via 203.0.113.255 dev dummy0 metric 1000
```

Before using this example, verify that `dummy0` does not already exist and the documentation subnet does not conflict with local routes. The two addresses share a `/31`; the nominal next hop is on the dummy link. Traffic falling back to this interface has no real upstream destination.

This differs from adding a route whose kernel type is literally `blackhole`: the documented recipe creates an interface and a gateway route. Follow the documented arrangement when addressing K3s's interface/default-route requirement rather than assuming every route that discards traffic is equivalent.

Keep explicit routes for internal networks that are not directly connected. Otherwise traffic to a remote site subnet, registry, or DNS server can fall into the dummy default and fail. A route that makes startup possible does not create missing node-to-node connectivity.

## Keep the node identity on the real network

When a dummy or multiple interfaces exist, make node and Flannel address selection deliberate. Merge the appropriate values into the existing K3s configuration on each node:

```yaml
# /etc/rancher/k3s/config.yaml; example for this one node
node-ip: 10.20.0.11
flannel-iface: enp1s0
```

Use each node's own reachable address and actual cluster interface. Do not advertise the dummy address as the node IP. The [agent CLI reference](https://docs.k3s.io/cli/agent) documents both options and notes that server nodes also accept agent options. An explicit node IP does not automatically remove other routing requirements.

Apply K3s configuration during normal node maintenance and verify the resulting InternalIP with `kubectl get nodes -o wide`. Preserve the correct interface's node-to-node connectivity and the ports required by your selected backend. The [K3s requirements](https://docs.k3s.io/installation/requirements) provide the baseline; a dummy interface does not bypass firewall or overlay requirements.

## Validate and persist the result

Recheck routes to the API server, registry, DNS server, and peer nodes. Confirm those destinations still use the intended real network. Then validate cross-node Pod communication and a known ClusterIP service with a diagnostic image already available offline. DNS tests alone cannot distinguish every service-routing failure.

The `ip` commands above modify runtime state. Persist the chosen interface and routes through the network manager that already owns the host, with ordering that makes them available before K3s starts. Test after a planned reboot, not just immediately after applying the commands.

Keep the route change and its purpose in node provisioning configuration. Your acceptance criteria are correct node addresses, working internal cluster traffic, and the intended isolation policy-not successful access to a public website.
