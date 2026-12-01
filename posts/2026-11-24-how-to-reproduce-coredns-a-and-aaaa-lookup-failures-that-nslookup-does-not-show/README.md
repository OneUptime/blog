# How to Reproduce CoreDNS A and AAAA Lookup Failures That nslookup Does Not Show

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Kubernetes, CoreDNS, DNS, Troubleshooting

Description: Reproduce intermittent DNS failures with the application's resolver, compare A and AAAA responses, and preserve the search-path and cache conditions that simple lookups can miss.

A successful `nslookup` does not settle an application DNS incident. The tool may ask different questions, use a different resolver, or hit a different cache state. `nslookup` can query AAAA records; the problem is assuming that one successful invocation reproduces the application's complete lookup.

Start with an affected destination whose expected address families you know. An IPv6-only result is suspicious only when the application should also receive an IPv4 address. Keep address resolution separate from whether the application can connect to those addresses.

## Preserve the failing environment

Record the affected Pod, container image, node, application runtime, CoreDNS version, and loaded Corefile. Read the application's actual resolver configuration:

```bash
NS=production
POD=checkout-example
CONTAINER=app

kubectl exec -n "$NS" "$POD" -c "$CONTAINER" -- cat /etc/resolv.conf
```

Replace the example identifiers. Preserve the nameserver, search domains, and `ndots` setting during the first reproduction. A separate diagnostic Pod can change the source IP, namespace, libc, and resolver behavior. Kubernetes documents checking resolution and configuration from the Pod as part of its [DNS debugging workflow](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/).

This matters particularly with `autopath @kubernetes`: CoreDNS derives the search path using the querying Pod's identity. An absolute query can bypass the search-path behavior you need to reproduce. [CoreDNS autopath documentation](https://coredns.io/plugins/autopath/).

## Run the application-shaped lookup

Prefer a small diagnostic hook using the application's existing resolver. For a Go application using `net.DefaultResolver`, this standalone command records the combined result without forcing IPv4 or replacing the resolver:

```go
package main

import (
	"context"
	"flag"
	"fmt"
	"log"
	"net"
	"time"
)

func main() {
	n := flag.Int("n", 12, "number of lookups")
	flag.Parse()
	if flag.NArg() != 1 || *n < 1 {
		log.Fatal("usage: dns-canary [-n 12] hostname")
	}
	host := flag.Arg(0)
	for i := 0; i < *n; i++ {
		start := time.Now()
		ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
		addrs, err := net.DefaultResolver.LookupIPAddr(ctx, host)
		cancel()
		v4, v6 := 0, 0
		for _, addr := range addrs {
			if addr.IP.To4() != nil {
				v4++
			} else {
				v6++
			}
		}
		fmt.Printf("time=%s host=%q ms=%d v4=%d v6=%d err=%v addrs=%v\n",
			start.UTC().Format(time.RFC3339Nano), host,
			time.Since(start).Milliseconds(), v4, v6, err, addrs)
		if i+1 < *n {
			time.Sleep(5 * time.Second)
		}
	}
}
```

Save it as `dns-canary.go` in an approved diagnostic build. With the Go toolchain available, run `go run dns-canary.go -n 12 api.example.com`, replacing the hostname with the actual destination. Keep the application's hostname spelling, including whether it has a trailing dot.

Match the application's build settings and resolver configuration. Go can use its own resolver or native resolver routines; `GODEBUG=netdns=1` reports the choice, while forcing `netdns=go` changes the experiment. An application with a custom resolver needs a corresponding hook. [Go name resolution and LookupIPAddr](https://pkg.go.dev/net).

The output is an address list, not a packet decoder. `v4=0 v6=2 err=<nil>` does **not** prove the A response was empty NOERROR. Capture the individual exchanges before naming the failure.

## Compare questions and responses during the same episode

From the affected network path, query the same resolver explicitly. Set `DNS_IP` to the observed resolver address and replace the example name:

```bash
DNS_IP=10.96.0.10
NAME=api.example.com.

dig @"$DNS_IP" "$NAME" A +time=2 +tries=1 +noall +comments +answer +authority
dig @"$DNS_IP" "$NAME" AAAA +time=2 +tries=1 +noall +comments +answer +authority
```

These absolute, sequential queries are a control, not a substitute for the runtime canary. Compare search-expanded questions seen in the trace too. Preserve response codes, answer types, CNAMEs, authority records, and TTLs; `+short` discards evidence. `+tcp` provides a separate transport comparison. [BIND dig reference](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility).

During a bounded diagnostic window, use this **directive inside the existing matching Corefile server block**:

```text
log . "client={remote}:{port} id={>id} type={type} name={name} proto={proto} rcode={rcode} duration={duration}" {
    class all
}
```

Deploy it through the normal configuration workflow and verify loading. Keep the CoreDNS replica identity with each log. Error-only logging misses negative and empty successful-code responses; query logs also do not expose every answer record. Use an approved packet capture for the corresponding client-to-CoreDNS and CoreDNS-to-upstream exchanges when necessary. Restore previous logging afterward. [CoreDNS log fields and classes](https://coredns.io/plugins/log/).

A Service address can route comparisons to different CoreDNS replicas. Identify the replica from logs or captures; compare against that same Pod where network access permits. If NodeLocal DNSCache intervenes, document that additional hop. Each comparison should identify the path it actually tested.

## Retest the failing path after a change

Keep the original Corefile and observe normal cache aging before restarting anything. Prefetch, stale serving, and negative caching can change which request reaches an upstream. A clean, freshly restarted cache may temporarily hide the episode. [CoreDNS cache behavior](https://coredns.io/plugins/cache/).

There is a historical example: upstream regression tests reproduced search-expanded A failures with `autopath @kubernetes` and background cache refresh in versions 1.14.3 and 1.14.6. The tested path passes in 1.14.7 after an ordering fix. This is a specific historical result, not proof that every IPv6-only lookup has that cause. [Upstream regression tests and version comparisons](https://github.com/coredns/coredns/pull/8528).

Evaluate your supported release or configuration change on a canary using the same runtime lookup, names, query load, and observation window. Success means the previously failing application-shaped path recovers, with the expected address families and usable connections—not merely that a one-off DNS command prints an address.
