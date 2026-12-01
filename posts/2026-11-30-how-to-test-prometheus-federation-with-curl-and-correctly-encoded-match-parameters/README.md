# How to Test Prometheus Federation with curl and Correctly Encoded match[] Parameters

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Prometheus, Observability, Monitoring

Description: Test a Prometheus federation selector with correctly encoded curl requests, distinguish empty data from HTTP failures, and carry the verified selector into scrape configuration.

A federation request passes through several parsers before Prometheus sees it: your shell, curl's URL handling, and the HTTP query decoder. A selector that works in the expression browser can fail on the command line because braces, brackets, quotes, and ampersands have meaning at different layers.

Start with one known series and construct the query parameters separately from the URL. This makes an empty result a useful diagnostic signal instead of a guessing game about escaping. The examples below were checked against a disposable Prometheus 3.16.0 server with ordinary float metrics.

## Establish a known source series

Use the address of the **source** Prometheus, including any reverse-proxy path prefix. This example assumes a local port-forward or a trusted local test server:

```bash
source_url='http://127.0.0.1:9090'

curl --silent --show-error --fail-with-body --get \
  "$source_url/api/v1/query" \
  --data-urlencode 'query=up{job="demo"}'
```

Replace `demo` with a real scrape job. Check that the JSON has `status: "success"` and a nonempty `data.result` array. An `up` value of zero still means the time series exists; it means that target's scrape failed.

The [HTTP API reference](https://prometheus.io/docs/prometheus/latest/querying/api/) documents this JSON endpoint. Federation returns metric exposition instead, so do not expect the same response shape from both URLs.

## Encode the parameter name and value

Send the same selector to `/federate`:

```bash
curl --silent --show-error --fail-with-body --get \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D=up{job="demo"}'
```

`--get` places the data in the URL query. In curl's `name=content` form, `--data-urlencode` encodes the **content**, while the name is expected to be encoded already. Writing `match%5B%5D` encodes the brackets in the name; the server decodes it to `match[]`. The [curl manual](https://curl.se/docs/manpage.html#--data-urlencode) describes that distinction.

Keep the whole parameter argument in single quotes. The shell then preserves the double quotes around `demo`. There is no reason to manually percent-encode the selector as well: doing so before `--data-urlencode` can double-encode percent signs.

A successful response contains a sample resembling this illustrative output:

```text
up{cluster="west",instance="127.0.0.1:9100",job="demo"} 1 1796000000000
```

Your labels, value and timestamp will differ. Comment lines beginning with `#` are exposition metadata. A trailing timestamp is normal for federation.

## Add selectors deliberately

Repeat the option to request another set of series:

```bash
curl --silent --show-error --fail-with-body --get \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D=up{job="demo"}' \
  --data-urlencode 'match%5B%5D={__name__="queue_depth",namespace="payments"}'
```

The result is the union of both selections. It is not an instruction to keep only `up` series in the `payments` namespace. To require several labels on the same series, put those matchers inside one selector. Prometheus defines this union behavior in its [federation documentation](https://prometheus.io/docs/prometheus/latest/federation/).

Federation accepts selectors such as `up{job="demo"}`. It does not evaluate arbitrary expressions such as `sum(up)` or `rate(http_requests_total[5m])`. Use `/api/v1/query` for those expressions, or create a recording rule and federate the stored result.

## Separate transport errors from selection errors

Capture headers and the response body without mixing them:

```bash
curl --silent --show-error --fail-with-body --get \
  --dump-header federation.headers \
  --output federation.body \
  --write-out 'HTTP %{http_code}\n' \
  "$source_url/federate" \
  --data-urlencode 'match%5B%5D=up{job="demo"}'
```

A 400 response suggests a malformed selector or request. A 401 or 403 points to authentication or authorization. A 404 often means the proxy path is wrong. A 200 response with no sample lines means the request completed but did not produce matching current samples; compare the exact selector at the source query API and inspect scrape freshness.

`--fail-with-body` needs curl 7.76.0 or newer. It preserves the response body while returning a failure exit status for HTTP errors. On an older curl, use `--fail` and inspect a separate diagnostic request if needed. For HTTPS, supply the appropriate trusted CA with `--cacert` when your internal CA is not already trusted; keep certificate verification enabled.

## Transfer the verified selector into configuration

The YAML configuration takes decoded parameter names and selectors:

```yaml
scrape_configs:
  - job_name: federation-demo
    metrics_path: /federate
    honor_labels: true
    params:
      'match[]':
        - 'up{job="demo"}'
    static_configs:
      - targets: ['source-prometheus.internal:9090']
```

Prometheus handles query encoding here. Do not put `match%5B%5D` into the YAML key. Validate the complete destination configuration with `promtool check config prometheus.yml`, deploy it through your usual configuration process, and inspect the federation target's last scrape error.

The local check confirmed encoded single and repeated parameters, a matching source query, and rejection of an aggregation passed as a selector. That verifies the request shape; authentication, proxies, and network access still need to be checked along your actual source-to-destination route.
