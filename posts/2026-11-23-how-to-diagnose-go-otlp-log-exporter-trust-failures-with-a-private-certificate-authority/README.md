# How to Diagnose Go OTLP Log Exporter Trust Failures with a Private Certificate Authority

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, OTLP, Go, TLS, Troubleshooting

Description: Diagnose private-CA trust failures in Go OTLP log exports by checking certificate chains, log-specific overrides, and gRPC connection ownership.

A Go application can export traces successfully while its log exporter reports `x509: certificate signed by unknown authority`. That does not establish that the Collector's certificate is broken. The log exporter may use a different endpoint, CA file, or gRPC connection.

This guide targets `go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc`. Start by recording the version actually built into your application. From its Go module directory, run:

```bash
go list -m go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc
```

Compare that release's documentation with your configuration. A historical issue involving an older exporter is not evidence that your installed version has the same behavior.

## Identify the failed check

Read the nested TLS error, not just the outer gRPC `Unavailable` status.

| Error detail | Investigation |
| --- | --- |
| `certificate signed by unknown authority` | Check the configured roots and the chain served by the endpoint. |
| Certificate valid for a different name | Compare the endpoint hostname with the certificate's DNS SANs. |
| Certificate expired or not yet valid | Check certificate dates and the application host's clock. |
| Server reports a missing client certificate | Investigate mutual TLS separately from server trust. |

In Go, `tls.Config.RootCAs` controls server trust. `Certificates` supplies a client identity when the server requests one. Adding a client certificate does not add a trusted server CA. Leaving `RootCAs` nil uses the host's root set, which can differ between your laptop and application container. See the [Go TLS configuration reference](https://pkg.go.dev/crypto/tls#Config).

Use a hostname present in the server certificate's Subject Alternative Name extension. Go's hostname verification ignores the legacy Common Name field; an IP endpoint requires a matching IP SAN. See [Certificate.VerifyHostname](https://pkg.go.dev/crypto/x509#Certificate.VerifyHostname).

## Verify the certificate presented on the actual route

Obtain the private CA certificate through your organization's trusted distribution process. In the following examples, `/etc/otel/pki/root-ca.pem` is an example mount path; replace it and the hostname with your deployment's values.

From the application's network environment, use OpenSSL 3.x to inspect the same endpoint:

```bash
openssl s_client \
  -connect otel.internal.example:4317 \
  -servername otel.internal.example \
  -verify_hostname otel.internal.example \
  -CAfile /etc/otel/pki/root-ca.pem \
  -verify_return_error \
  -alpn h2 \
  -showcerts </dev/null
```

Look for successful certificate verification and negotiated ALPN `h2`. `-servername` selects the TLS virtual host; `-verify_hostname` checks its identity. `-verify_return_error` matters because the diagnostic client otherwise can continue after certificate verification errors. These options are documented in the [OpenSSL client manual](https://docs.openssl.org/3.5/man1/openssl-s_client/).

If chain verification fails, inspect the certificates printed by `-showcerts`. Confirm that the TLS terminator serves the required intermediate certificates and that your trusted root belongs to that chain. An ingress might present a different certificate from the Collector itself. Correct the served chain or CA distribution before changing exporter settings. OpenSSL success narrows the investigation; it does not prove that the Go process loaded the same trust material.

## Check log-specific configuration and connection ownership

For environment-driven configuration, set the log endpoint and its trust file before starting the application:

```bash
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT='https://otel.internal.example:4317'
export OTEL_EXPORTER_OTLP_LOGS_CERTIFICATE='/etc/otel/pki/root-ca.pem'
```

Then construct the exporter with `otlploggrpc.New(ctx)` without conflicting connection options. These variables configure that exporter; they do not create a logger provider or connect your logging library automatically.

Audit these precedence rules in the [Go log exporter documentation](https://pkg.go.dev/go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc):

- `OTEL_EXPORTER_OTLP_LOGS_CERTIFICATE` overrides `OTEL_EXPORTER_OTLP_CERTIFICATE`.
- `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` overrides the common endpoint.
- `WithTLSCredentials` supplies explicit credentials instead of the certificate-file configuration.
- `WithGRPCConn` supplies an already configured connection; exporter connection options cannot repair its TLS settings.

Check file readability inside the running container under the application's user. Also inspect constructor options and custom dial options in code. Changing deployment environment variables will not replace credentials attached to a caller-owned gRPC connection.

## Make the trust configuration explicit when needed

This factory belongs in your application's telemetry setup. It uses a dedicated private-CA pool, so the endpoint must chain to a certificate in that pool:

```go
package telemetry

import (
	"context"
	"crypto/tls"
	"crypto/x509"
	"fmt"
	"os"

	"go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc"
	"google.golang.org/grpc/credentials"
)

func NewLogExporter(ctx context.Context) (*otlploggrpc.Exporter, error) {
	pemBytes, err := os.ReadFile("/etc/otel/pki/root-ca.pem")
	if err != nil {
		return nil, fmt.Errorf("read log exporter CA: %w", err)
	}
	roots := x509.NewCertPool()
	if !roots.AppendCertsFromPEM(pemBytes) {
		return nil, fmt.Errorf("log exporter CA contains no parseable certificates")
	}
	creds := credentials.NewTLS(&tls.Config{
		RootCAs:    roots,
		MinVersion: tls.VersionTLS12,
	})
	return otlploggrpc.New(ctx,
		otlploggrpc.WithEndpointURL("https://otel.internal.example:4317"),
		otlploggrpc.WithTLSCredentials(creds),
	)
}
```

`AppendCertsFromPEM` reports whether it parsed any certificates; it does not prove that the file contains the correct CA. If retaining public roots is required, start with `x509.SystemCertPool()`, handle its error, and append your approved private root. See the [Go certificate-pool reference](https://pkg.go.dev/crypto/x509#CertPool).

Keep certificate verification enabled. `WithInsecure()` requests an unencrypted connection; it does not mean TLS with verification disabled. In the current exporter, explicit TLS credentials and a successfully loaded environment TLS configuration take precedence over that request. `InsecureSkipVerify` disables ordinary chain and hostname checks within TLS. Neither option repairs trust. The [exporter connection source](https://github.com/open-telemetry/opentelemetry-go/blob/main/exporters/otlp/otlplog/otlploggrpc/client.go) and [Go TLS reference](https://pkg.go.dev/crypto/tls#Config) describe the distinction.

## Verify an actual log export

Attach the exporter to a batch processor in your logger provider and emit a uniquely identifiable diagnostic record through that provider or its configured logging bridge. Call the provider's `ForceFlush` with a bounded context, check its returned error, and locate the record in the receiving logs pipeline. Also capture asynchronous SDK errors through your application's error handling.

Flush the **logger provider**: it flushes processors. The exporter's own `ForceFlush` is a no-op. See the [logger provider API](https://pkg.go.dev/go.opentelemetry.io/otel/sdk/log#LoggerProvider.ForceFlush) and [exporter API](https://pkg.go.dev/go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc#Exporter.ForceFlush). Successful construction alone is insufficient evidence of a successful export.

If TLS errors disappear but the record remains missing, inspect authentication, logs pipeline routing, and application logging integration next. Keep the working CA configuration while investigating that separate stage.

## References

- [OTLP exporter certificate and client-certificate settings](https://opentelemetry.io/docs/specs/otel/protocol/exporter/)
- [Go OTLP gRPC log exporter](https://pkg.go.dev/go.opentelemetry.io/otel/exporters/otlp/otlplog/otlploggrpc)
- [Go X.509 certificate verification](https://pkg.go.dev/crypto/x509)
- [OpenSSL s_client](https://docs.openssl.org/3.5/man1/openssl-s_client/)
