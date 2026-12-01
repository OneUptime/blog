# How to Reload Go HTTPS Server Certificates with GetCertificate and a Synchronized Cache

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, HTTPS, TLS, Certificate Rotation

Description: Reload a Go HTTPS server's certificate through GetCertificate, publish immutable pairs in a synchronized cache, and verify rotation with new full TLS handshakes.

An HTTPS listener does not need to restart for every certificate renewal. Go's `tls.Config.GetCertificate` can select the currently installed certificate during a handshake. The useful design keeps certificate loading outside that callback, then makes the callback a fast lookup of a validated, immutable object.

This example serves one identity and uses APIs tested with Go 1.26.0. Certificate issuance, file watching, and deployment-specific acceptance policy remain separate responsibilities.

## Keep the TLS configuration stable

Do not assign new values into a running server's `TLSConfig.Certificates` slice. Configure the callback before serving and update the cache it references. The [Go TLS configuration contract](https://pkg.go.dev/crypto/tls#Config) says a configuration passed to TLS must not subsequently be modified, and certificates returned by callbacks must remain unmodified.

Leave `Certificates` empty in this design. `GetCertificate` is called when the client supplies SNI or when that slice is empty. Keeping a static certificate alongside the callback can therefore create different selection behavior for clients without SNI. The exact condition is visible in [Go 1.26.0's certificate selection implementation](https://github.com/golang/go/blob/go1.26.0/src/crypto/tls/common.go).

## Publish a complete candidate

Put this helper in a Go package. Pass the initial certificate chain and private key as PEM byte slices to `NewServer`; it returns both the configured HTTP server and the cache used for later replacements.

```go
package server

import (
    "crypto/tls"
    "fmt"
    "net/http"
    "sync"
    "time"
)

type CertificateCache struct {
    mu      sync.RWMutex
    current *tls.Certificate
}

// Call Replace from one serialized reload worker with one coherent PEM pair.
func (c *CertificateCache) Replace(certPEM, keyPEM []byte) error {
    candidate, err := tls.X509KeyPair(certPEM, keyPEM)
    if err != nil {
        return err
    }
    // Apply deployment-specific name, validity, chain, and EKU checks here.
    c.mu.Lock()
    c.current = &candidate
    c.mu.Unlock()
    return nil
}

func (c *CertificateCache) GetCertificate(hello *tls.ClientHelloInfo) (*tls.Certificate, error) {
    c.mu.RLock()
    cert := c.current
    c.mu.RUnlock()
    if cert == nil {
        return nil, fmt.Errorf("no serving certificate installed")
    }
    if err := hello.SupportsCertificate(cert); err != nil {
        return nil, err
    }
    return cert, nil // Never modify cert or its nested fields afterward.
}

func NewServer(addr string, handler http.Handler, certPEM, keyPEM []byte) (*http.Server, *CertificateCache, error) {
    cache := new(CertificateCache)
    if err := cache.Replace(certPEM, keyPEM); err != nil {
        return nil, nil, err
    }
    srv := &http.Server{
        Addr:              addr,
        Handler:           handler,
        ReadHeaderTimeout: 5 * time.Second,
        TLSConfig: &tls.Config{
            MinVersion:     tls.VersionTLS12,
            GetCertificate: cache.GetCertificate,
            // Leave Certificates empty: all certificate selection uses cache.
        },
    }
    return srv, cache, nil
}
```

Call `srv.ListenAndServeTLS("", "")` on the returned server, handling its returned error in your normal server lifecycle. Empty filenames are appropriate because the callback supplies the certificate. This behavior is documented for [Server.ListenAndServeTLS](https://pkg.go.dev/net/http#Server.ListenAndServeTLS) and implemented by [Go 1.26.0's HTTP server](https://github.com/golang/go/blob/go1.26.0/src/net/http/server.go). Supplying filenames would unnecessarily introduce another source of certificate state.

The cache lock covers only pointer access. Parsing happens before the write lock, so slow loading does not block every handshake. Call `Replace` from one serialized reload worker, including the reading and validation steps, to preserve update ordering. Concurrent handshake callbacks are safe; concurrent reload workers need additional ordering coordination.

Releasing the read lock before returning the pointer is safe because the old object remains immutable and reachable by the handshake using it. Replacing the cache pointer does not invalidate that older object. Do not reuse its certificate slices, edit its parsed leaf, or replace its private key in place.

## Add the reload worker's acceptance policy

The sample `Replace` checks that PEM parsing succeeds and that the private key matches the leaf. A parseable pair can still be expired, issued for the wrong name, missing intermediates, or unacceptable to your clients. Apply those checks at the marked point before publication. [Go's x509 verifier](https://pkg.go.dev/crypto/x509#Certificate.Verify) can validate a chain against explicit roots with a hostname, time, and server-authentication usage policy.

`hello.SupportsCertificate` checks whether the selected certificate is compatible with that client's request. It does not replace your issuance policy or establish that the remote client trusts the certificate. For multiple hostnames or RSA/ECDSA alternatives, use a validated immutable collection and select by the ClientHello instead of returning one global identity.

Feed the worker coherent bytes. With Kubernetes Secret volumes, resolve the generation directory once and read both PEM files from it; do not follow two independently changing visible paths. Reject incomplete reads and keep the previous pair. A watcher or timer should retry, and successful installation should update a public fingerprint, expiry gauge, and last-success timestamp.

## Verify what each connection observes

Certificate replacement affects certificate selection for new full handshakes. It does not renegotiate an established HTTP/1.1 connection or HTTP/2 stream. TLS session resumption can also avoid presenting the freshly selected chain, so a fresh TCP connection alone is not always sufficient evidence.

For a controlled regression test, disable server session tickets and leave the client's session cache nil before starting the endpoints. Keep verification enabled with a temporary CA and the correct server name. Exercise this sequence:

1. Start with certificate A and make a request through a reusable HTTP client.
2. Install certificate B and reuse the existing connection; its TLS state still identifies A.
3. Create a fresh client transport and request again; the peer serial must identify B.
4. Submit a mismatched pair and repeat a full handshake; B must remain installed.
5. Run concurrent full handshakes while the single reload worker alternates valid pairs.

That sequence passed on a loopback HTTPS server with Go 1.26.0 under the race detector. A separate handshake verified the callback path without SNI. The fixture generated its own CA and keys and stopped the server afterward; it did not validate a Kubernetes rollout or every client's resumption policy.

In production, probe the endpoint where TLS actually terminates. A load balancer's certificate can hide an application's successful rotation. If the service must retire existing connections by a deadline, plan connection draining separately from cache replacement and account for active requests. The cache solves certificate selection; the rollout is complete when clients can establish the intended authenticated connections.
