# How to Rotate Go mTLS Client Certificates Without Rebuilding Every HTTP Client

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Go, mTLS, TLS, Certificate Rotation

Description: Rotate a Go mTLS client identity through GetClientCertificate while retaining a reusable HTTP transport, and distinguish cache replacement from connection draining.

Recreating every `http.Client` whenever a client certificate changes spreads rotation logic through application code and discards useful connection pools. Instead, configure one reusable transport with a callback that reads the current client identity from a synchronized cache.

The callback handles certificate selection during authentication. Existing connections still have their established TLS identity, so changing the cache and retiring pooled connections are separate parts of the rollout.

## Put the rotating identity behind a callback

Go calls `GetClientCertificate` when the server requests a client certificate. If the callback is configured, the static `Certificates` slice is ignored. The callback must return a non-nil certificate when it returns no error; an empty certificate means the client sends no certificate. For a service requiring mTLS, returning an explicit error when no usable identity exists is clearer. These rules are in the [TLS configuration documentation](https://pkg.go.dev/crypto/tls#Config).

Here is a helper package for Go 1.26.0. Create an `Identity`, call `Install` successfully before sending requests, and pass it to `NewClient` with the CA pool used to verify the remote server.

```go
package client

import (
    "crypto/tls"
    "crypto/x509"
    "fmt"
    "net/http"
    "sync/atomic"
    "time"
)

type Identity struct {
    current atomic.Pointer[tls.Certificate]
}

// Use one reload worker and pass bytes from one complete generation.
func (i *Identity) Install(certPEM, keyPEM []byte) error {
    candidate, err := tls.X509KeyPair(certPEM, keyPEM)
    if err != nil {
        return err
    }
    // Check validity, client-auth usage, and workload identity policy here.
    i.current.Store(&candidate)
    return nil
}

func (i *Identity) GetClientCertificate(request *tls.CertificateRequestInfo) (*tls.Certificate, error) {
    cert := i.current.Load()
    if cert == nil {
        return nil, fmt.Errorf("no client identity installed")
    }
    if err := request.SupportsCertificate(cert); err != nil {
        return nil, fmt.Errorf("client identity incompatible: %w", err)
    }
    return cert, nil // The published certificate and key stay immutable.
}

func NewClient(roots *x509.CertPool, identity *Identity) (*http.Client, *http.Transport) {
    transport := http.DefaultTransport.(*http.Transport).Clone()
    transport.TLSClientConfig = &tls.Config{
        MinVersion:           tls.VersionTLS12,
        RootCAs:              roots,
        GetClientCertificate: identity.GetClientCertificate,
        ClientSessionCache:   nil, // No client-side TLS session resumption.
    }
    client := &http.Client{Transport: transport, Timeout: 30 * time.Second}
    return client, transport
}

func Rotate(identity *Identity, transport *http.Transport, certPEM, keyPEM []byte) error {
    if err := identity.Install(certPEM, keyPEM); err != nil {
        return err
    }
    transport.CloseIdleConnections()
    return nil
}
```

Retain the returned client, transport, and identity. Call `Rotate` from your renewal worker after obtaining the next coherent certificate/key pair. Multiple higher-level clients can share the same transport if they need different timeouts or redirect policies. If your application genuinely has several transports, arrange idle-connection retirement for each affected pool.

The example clones the standard transport to retain its connection and timeout defaults. Go recommends reusing clients and transports because they are safe for concurrent requests and maintain internal state. See the [net/http overview](https://pkg.go.dev/net/http#hdr-Clients_and_Transports).

## Validate before publication

`Install` parses a pair and atomically publishes the resulting pointer. Add your required validity, client-authentication usage, issuer, and workload-identity checks before that store. A matching key does not establish authorization. For example, a new certificate can have the correct key but an unexpected URI identity that the server will reject.

Keep loading serialized so an older candidate cannot finish after a newer one and overwrite it. Read a certificate chain and key from one immutable generation; a Kubernetes mount's visible paths can change between reads. On failure, retain the previous identity, record the rejection, and retry. Track its expiry so repeated rejected replacements cannot remain unnoticed until authentication fails.

`SupportsCertificate` checks compatibility with the server's certificate request, including signature algorithms and advertised acceptable CA names. It does not prove the server trusts or authorizes the identity. The [Go 1.26.0 implementation](https://github.com/golang/go/blob/go1.26.0/src/crypto/tls/common.go) shows these selection checks. Supply the leaf followed by required intermediates, and test the server's actual validation policy.

Once published, keep the certificate, key, and nested fields immutable. Also keep the transport's `tls.Config` and the server-verification root pool unchanged after use. `RootCAs` authenticates the remote server; the server maintains its own trust for your client certificate. Coordinate a client issuing-CA change with that server trust before presenting the new identity.

## Understand what idle draining accomplishes

After publication, `CloseIdleConnections` closes reusable connections that are currently idle. It does not interrupt active requests or active HTTP/2 streams, as documented by [Transport.CloseIdleConnections](https://pkg.go.dev/net/http#Transport.CloseIdleConnections) and implemented in [Go 1.26.0's transport](https://github.com/golang/go/blob/go1.26.0/src/net/http/transport.go).

Therefore, `Rotate` does not guarantee that every subsequent request immediately uses the new certificate. A request may race publication, use an already active multiplexed connection, or have completed certificate selection before the swap. For routine renewal, allow an overlap window. For a strict retirement deadline, coordinate request admission and connection draining with the server; a cache update alone is insufficient.

The example leaves the client session cache nil, disabling client-side TLS session resumption. That makes new connections perform full authentication, at the cost of foregoing resumption benefits. If your service enables a session cache, plan its lifetime or invalidation with identity rotation; replacing a certificate pointer does not automatically invalidate resumable sessions. Do not mutate a live TLS configuration to change that setting.

## Test from the server's point of view

Have a temporary mTLS test server report the authenticated client certificate serial. Configure it with `RequireAndVerifyClientCert` and a temporary client CA; keep the client's hostname and server-chain verification enabled.

The local regression test for this helper used one client and one transport throughout. It observed identity A initially, still observed A on the pooled connection after publishing B, and observed B after closing idle connections. A mismatched replacement was rejected. An active B request remained successful while the cache rotated back to A and idle connections were closed.

Those assertions passed with Go 1.26.0 under the race detector on a loopback HTTP/1.1 server, with session resumption disabled. The fixture used generated temporary keys and closed its server and transport connections afterward. HTTP/2 draining, production authorization rules, and Kubernetes delivery require their own integration checks.

Record installation success and the server-observed identity separately. If the callback runs but authentication fails, inspect chain, CA overlap, and workload authorization. If the callback does not run, check connection reuse, session resumption, and whether the server actually requested a certificate. That distinction prevents rebuilding clients to solve a problem that belongs to connection lifecycle or peer policy.
