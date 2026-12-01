# How to Put Infisical Behind NGINX or Traefik with the Correct `SITE_URL`, TLS Headers, and Trusted Proxy CIDRs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Nginx, Traefik, Security

Description: Configure Infisical behind a TLS-terminating NGINX or Traefik proxy with the public SITE_URL, explicit trusted proxy CIDRs, and headers that clients cannot choose.

A reverse proxy can serve Infisical over HTTPS while the application receives HTTP on a private listener. That arrangement needs three settings to agree: the public URL, the request metadata supplied by the proxy, and the addresses Infisical trusts to supply that metadata.

This guide uses **Infisical v0.167.17** as its application reference and shows two alternative direct-to-internet TLS proxies. The example public origin is `https://secrets.example.com`. Infisical and the chosen proxy share a host network namespace, with the application listening on `127.0.0.1:8080`. Existing PostgreSQL, Redis, encryption keys, and authentication configuration are prerequisites.

Separate Docker containers do not share loopback. For that deployment, substitute the reachable private backend address and trust the source address Infisical actually sees on its socket. A published host port or Kubernetes Service IP does not, by itself, tell you that source address.

## Set the external origin and the trusted hop

Add these settings to the application's existing environment:

```dotenv
SITE_URL=https://secrets.example.com
HTTPS_ENABLED=true
HOST=127.0.0.1
PORT=8080
TRUSTED_PROXY_CIDRS=127.0.0.1/32
```

`SITE_URL` is the URL users and integrations reach, including the public scheme and any nonstandard port. Do not set it to the internal HTTP upstream. Use a dedicated hostname at `/` for these examples; they do not configure a subpath deployment. Infisical also uses `SITE_URL` as its default CORS origin. See the [environment configuration reference](https://infisical.com/docs/self-hosting/configuration/envars).

`HTTPS_ENABLED=true` is separate from `SITE_URL`. In the pinned [refresh-token handler](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/server/routes/v1/auth-router.ts), it controls the refresh-token cookie's `Secure` attribute. It does not turn the application's HTTP listener into a TLS listener.

Set `TRUSTED_PROXY_CIDRS` explicitly. In this release, leaving it unset makes Infisical use its legacy trust-all behavior. With a configured value, its [IP plugin](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/server/plugins/ip.ts) uses Fastify's trusted proxy chain instead of selecting from alternate client-IP headers. The locked Fastify version also checks whether the immediate socket peer is trusted before accepting forwarded host and protocol values. See the [application configuration](https://github.com/Infisical/infisical/blob/v0.167.17/backend/src/server/app.ts) and [pinned Fastify implementation](https://github.com/fastify/fastify/blob/v5.12.7/lib/request.js).

For the host-local example, that peer is `127.0.0.1`. For another topology, use the narrow proxy addresses or CIDRs appropriate to it, separated by commas. Do not enter end-user IP ranges or a broad private network merely because the proxy runs somewhere inside it. Network restrictions must also prevent clients from reaching the application listener directly; header parsing is not a firewall.

Restart or recreate the application with the updated environment using your deployment's normal procedure. Choose one proxy configuration below.

## Option 1: NGINX terminates TLS

Obtain a certificate for `secrets.example.com` and arrange renewal before exposing the service. The following file belongs inside NGINX's `http` context, for example through the distribution's `conf.d` include. Replace the certificate paths with your installed full chain and private key.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name secrets.example.com;
    return 308 https://secrets.example.com$request_uri;
}

server {
    listen 443 ssl;
    server_name secrets.example.com;

    ssl_certificate     /etc/tls/infisical/fullchain.pem;
    ssl_certificate_key /etc/tls/infisical/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;

        proxy_set_header Host              secrets.example.com;
        proxy_set_header X-Forwarded-Host  secrets.example.com;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-Port  443;
        proxy_set_header X-Forwarded-For   $remote_addr;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header Forwarded        "";

        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

At this direct public edge, `X-Forwarded-For` is overwritten with NGINX's client address. Appending a caller-supplied chain with `$proxy_add_x_forwarded_for` would preserve input that this topology has no reason to trust. The public host and scheme are fixed for this dedicated virtual host, and the unused RFC `Forwarded` header is removed.

Keep the complete `proxy_set_header` set in this location: NGINX inherits those directives from a parent only when the child defines none. An empty value suppresses a header. The `Upgrade` and `Connection` pair supports WebSocket upgrade forwarding. These behaviors are documented in the [proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header) and [WebSocket proxying guide](https://nginx.org/en/docs/http/websocket.html).

Check the effective configuration, including other included files, and reload only if it passes:

```bash
sudo nginx -t && sudo nginx -s reload
```

This assumes no earlier load balancer or inherited `real_ip` configuration changes `$remote_addr`. If there is an upstream load balancer, configure NGINX's [real-IP module](https://nginx.org/en/docs/http/ngx_http_realip_module.html) to trust only that load balancer's actual source ranges. Do not accept client-IP rewriting from arbitrary internet clients.

## Option 2: Traefik terminates TLS

For a Traefik file-provider deployment, put the following static configuration in `traefik.yml`. The public entry point has no trusted upstream proxies because clients connect directly to it.

```yaml
entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
          permanent: true
  websecure:
    address: ":443"
    forwardedHeaders:
      insecure: false
      trustedIPs: []

providers:
  file:
    filename: /etc/traefik/infisical-dynamic.yml
```

Put the routing and certificate configuration in `/etc/traefik/infisical-dynamic.yml`:

```yaml
http:
  routers:
    infisical:
      rule: "Host(`secrets.example.com`)"
      entryPoints:
        - websecure
      service: infisical
      middlewares:
        - infisical-edge-headers
      tls: {}

  services:
    infisical:
      loadBalancer:
        passHostHeader: true
        servers:
          - url: http://127.0.0.1:8080

  middlewares:
    infisical-edge-headers:
      headers:
        customRequestHeaders:
          X-Forwarded-Host: secrets.example.com
          X-Forwarded-Proto: https
          X-Forwarded-Port: "443"
          Forwarded: ""

tls:
  certificates:
    - certFile: /etc/tls/infisical/fullchain.pem
      keyFile: /etc/tls/infisical/privkey.pem
```

Traefik generates the forwarded client address; the middleware fixes the public origin for this router. `forwardedHeaders.insecure: false` with no trusted upstream addresses prevents accepting a client's supplied `X-Forwarded-*` values as trusted input at this edge. RFC `Forwarded` is a separate header and is explicitly removed by the middleware. See [entry point trust](https://doc.traefik.io/traefik/reference/install-configuration/entrypoints/) and [header removal](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/headers/).

The router accepts the intended host, the service preserves it, and the certificate is selected during TLS negotiation. Certificate renewal and reloading remain part of your deployment's operations. See [service configuration](https://doc.traefik.io/traefik/reference/routing-configuration/http/load-balancing/service/) and [file-provided certificates](https://doc.traefik.io/traefik/reference/routing-configuration/http/tls/tls-certificates/).

Start Traefik with that static file through your service manager or container configuration; the equivalent foreground invocation is:

```bash
traefik --configFile=/etc/traefik/traefik.yml
```

If a CDN or load balancer precedes Traefik, replace the empty `trustedIPs` list with that upstream's source ranges. That list governs metadata entering Traefik. Infisical's `TRUSTED_PROXY_CIDRS` still identifies the proxy addresses connecting to Infisical. These are two different hops.

## Verify the public path and the application behavior

Once DNS points to the proxy, check TLS and the HTTP redirect without disabling certificate verification:

```bash
curl --fail --show-error --silent \
  https://secrets.example.com/api/status

curl --show-error --silent --output /dev/null --dump-header - \
  http://secrets.example.com/
```

The first request should succeed over a certificate valid for the public hostname. The second should redirect to the HTTPS origin. `/api/status` is a useful application readiness check, but it does not prove login, session renewal, or every integration works through the proxy.

In a staging deployment, also send deliberately misleading forwarded headers:

```bash
curl --fail --show-error --silent \
  -H 'X-Forwarded-For: 203.0.113.77' \
  -H 'X-Forwarded-Host: attacker.example' \
  -H 'X-Forwarded-Proto: http' \
  -H 'Forwarded: for=203.0.113.77;proto=http;host=attacker.example' \
  https://secrets.example.com/api/status
```

A successful status response alone cannot show which client IP Infisical used. Correlate the request with authorized staging request or audit instrumentation: the selected client address should come from the connection and trusted chain, not the supplied spoofed address. Do not add a public endpoint that exposes request headers to perform this check.

Finally, sign in through the public URL and exercise session renewal and the integrations you use. Inspect redirects and generated links for the public HTTPS origin, and inspect the refresh-token cookie's Secure attribute in the browser. If the client address is wrong, first verify the actual backend socket peer; if links are wrong, verify the effective `SITE_URL`. Recheck application environment changes, proxy includes, and any extra load-balancer hop before broadening trusted CIDRs.

The proxy examples were checked with NGINX 1.31.10 and Traefik 3.8.0 against a private recording backend, using local test certificates and substituted ports and paths. Those checks establish proxy configuration and header behavior. They do not replace an Infisical login test, production certificate renewal, or validation of your network's actual proxy addresses.
