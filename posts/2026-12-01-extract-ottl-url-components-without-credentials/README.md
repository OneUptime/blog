# Extract URL Components with OTTL Without Exporting Credentials

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Data Privacy, URL Parsing

Description: Extract selected URL components with OTTL while removing raw copies, suppressing credential-bearing parse errors, and testing exported records.

OTTL's `URL()` converter can turn a URL into useful attributes, but its result also contains the original URL, username, and password. Merging the entire result into telemetry publishes those fields.

This example uses **OpenTelemetry Collector Contrib 0.166.0** to produce a deliberately smaller access-log record: scheme, host, optional explicit port, and a status flag. It drops the path, query, fragment, and original URL rather than attempting to recognize every possible secret.

## Know What the Parser Returns

For this synthetic input:

```text
https://CANARY_USER:CANARY_PASS@example.test:8443/CANARY_PATH.gif?token=CANARY_QUERY#CANARY_FRAGMENT
```

`URL()` returns a flat map with dotted keys, not a nested `url` object. The [released converter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_url.go) delegates to `ParseURI` with its semantic-convention naming option enabled. The [parser implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/internal/coreinternal/parseutils/uri.go) determines the actual fields:

| Returned fields for this input | Our export decision |
|---|---|
| `url.scheme`, `url.domain` | Keep |
| `url.port` | Keep as an integer; do not invent a default port |
| `url.username`, `url.password`, `url.user_info` | Drop |
| `url.original` | Drop |
| `url.path`, `url.query`, `url.fragment`, `url.extension` | Drop |

The converter is a parser, not a sanitizer. Percent-encoded credentials can also become decoded username/password values. Keeping only the fields you need is easier to verify than deleting a few known credential keys from a larger map.

```mermaid
flowchart LR
    A[Raw URL] --> B[URL converter]
    B --> C[Scheme, host, explicit port]
    B --> D[Credentials and original URL]
    B --> E[Path, query and fragment]
    C --> F[Selected exported attributes]
    D --> G[Discard]
    E --> G
```

OpenTelemetry's [URL conventions](https://opentelemetry.io/docs/specs/semconv/registry/attributes/url/) prohibit embedded username/password credentials in `url.full`. Conversely, `url.original` describes the unmodified original and can contain credentials. This pipeline omits both fields; it does not label a sanitized reconstruction as the original. Paths, query values, and even hostnames can contain sensitive application data, so the retained host still needs approval for your source's data contract.

## Define the Record You Intend to Keep

Use this recipe on a dedicated access-log stream whose raw URL arrives in `request.url`. The producer may also copy it into the body, other log attributes, resource attributes, or scope attributes. The example handles those copies by replacing the body and narrowing each attribute map.

It retains only trusted `http.request.method`, `service.name`, and the fixture's `test.case` label, then adds selected URL components. Remove `test.case` from the production allowlist. Log trace/span IDs remain untouched. Scope names and versions, schema URLs, severity text, and other textual fields are outside this input contract: inspect those separately if your producer puts URLs there. A different pipeline exporting the original records would also bypass this transformation.

## Remove Raw Copies Before Parsing

Parsing malformed input can return an error containing the offending URL. In the local test, `error_mode: ignore` logged a fake password from an invalid URL. For this group, use `silent`, which continues after statement errors without logging them. The [transform processor documentation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) defines that distinction.

Create a fresh scratch directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24518

processors:
  transform/url:
    error_mode: silent
    log_statements:
      - context: log
        statements:
          - set(log.cache["raw_url"], log.attributes["request.url"]) where IsString(log.attributes["request.url"])
          - keep_keys(log.attributes, ["http.request.method", "test.case"])
          - keep_keys(resource.attributes, ["service.name"])
          - keep_keys(scope.attributes, [])
          - set(log.body, "HTTP request")
          - set(log.attributes["url.accepted"], false)
          - set(log.cache["parsed_url"], URL(log.cache["raw_url"])) where IsString(log.cache["raw_url"])
          - set(log.cache["accepted"], true) where IsMap(log.cache["parsed_url"]) and (log.cache["parsed_url"]["url.scheme"] == "http" or log.cache["parsed_url"]["url.scheme"] == "https") and log.cache["parsed_url"]["url.domain"] != ""
          - keep_keys(log.cache["parsed_url"], ["url.scheme", "url.domain", "url.port"]) where log.cache["accepted"] == true
          - merge_maps(log.attributes, log.cache["parsed_url"], "upsert") where log.cache["accepted"] == true
          - set(log.attributes["url.accepted"], true) where log.cache["accepted"] == true
          - keep_keys(log.cache, [])

exporters:
  file:
    path: ./logs.jsonl

service:
  telemetry:
    logs:
      level: info
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/url]
      exporters: [file]
```

Keep these statements in one explicit log-context group. The temporary cache carries the URL through that record's transformation and is cleared afterward. It is not an encrypted secret store. Do not enable transform debug logging or a raw-data debug exporter on sensitive input: debug context can expose data before cleanup.

```mermaid
flowchart TD
    A[Copy source URL into temporary cache] --> B[Remove raw attributes and replace body]
    B --> C[Try URL parsing silently]
    C --> D{HTTP or HTTPS with a host?}
    D -->|Yes| E[Keep three selected components]
    D -->|No or parse failed| F[Keep accepted flag false]
    E --> G[Clear cache and export stripped record]
    F --> G
```

The parser accepts more than absolute HTTP URLs, including relative references and query-only input. Our acceptance rule rejects those without promoting their fields. `url.accepted` is a custom extraction-status flag, not authorization, a reachability check, or comprehensive URL validation.

All runtime errors in this group are suppressed, so a true flag and correct output must be tested together. With this fixed sequence, cleanup occurs before the fallible parser call; a parse failure therefore does not preserve the original fields. Reordering the statements or changing their types can invalidate that property.

## Test Output and Diagnostic Logs

Validate the configuration, then start the Collector with its diagnostics captured:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml > collector.log 2>&1
```

Wait for the ready message in `collector.log`. In a second terminal in the same directory, save the following as `probe.py` and run `python3 probe.py`. Use fresh output files for each run.

```python
import json
import time
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

def s(value):
    return {"stringValue": value}

def kv(key, value):
    return {"key": key, "value": value}

raw = "https://CANARY_USER:CANARY_PASS@example.test:8443/CANARY_PATH.gif?token=CANARY_QUERY#CANARY_FRAGMENT"
trace_id = "0123456789abcdef0123456789abcdef"
span_id = "0123456789abcdef"
cases = {
    "credentials": s(raw),
    "encoded": s("https://CANARY%5FUSER:CANARY%5FPASS@example.test/"),
    "no_port": s("https://example.test/"),
    "malformed": s("https://CANARY_USER:CANARY_PASS@example.test/%ZZ"),
    "relative": s("/CANARY_PATH?token=CANARY_QUERY"),
    "query_only": s("?token=CANARY_QUERY"),
    "empty": s(""),
    "nonstring": {"intValue": "7"},
    "missing": None,
}
records = []
for name, value in cases.items():
    attrs = [kv("test.case", s(name)), kv("http.request.method", s("GET")),
             kv("url.original", s(raw)), kv("url.full", s(raw))]
    if value is not None:
        attrs.append(kv("request.url", value))
    records.append({"body": s(raw), "attributes": attrs,
                    "traceId": trace_id, "spanId": span_id})
payload = {"resourceLogs": [{
    "resource": {"attributes": [kv("service.name", s("edge-gateway")),
                                kv("raw.url", s(raw))]},
    "scopeLogs": [{"scope": {"name": "accesslog", "attributes": [kv("raw.url", s(raw))]},
                   "logRecords": records}]}]}
request = Request("http://127.0.0.1:24518/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=5) as response:
    assert response.status == 200
    response.read()

deadline = time.monotonic() + 15
while True:
    output = []
    try:
        text = Path("logs.jsonl").read_text()
        for line in text.splitlines():
            for resource in json.loads(line)["resourceLogs"]:
                assert resource["resource"]["attributes"] == [kv("service.name", s("edge-gateway"))]
                for scope in resource["scopeLogs"]:
                    assert not scope.get("scope", {}).get("attributes")
                    output.extend(scope.get("logRecords", []))
    except (FileNotFoundError, json.JSONDecodeError):
        pass
    if len(output) >= len(cases):
        break
    assert time.monotonic() < deadline, "Timed out waiting for exported records"
    time.sleep(0.1)

assert len(output) == len(cases)
seen = set()
for record in output:
    attrs = {a["key"]: a["value"] for a in record["attributes"]}
    assert len(attrs) == len(record["attributes"]), "Duplicate attributes"
    name = attrs["test.case"]["stringValue"]
    assert name in cases and name not in seen
    seen.add(name)
    accepted = name in {"credentials", "encoded", "no_port"}
    expected = {"test.case": s(name), "http.request.method": s("GET"),
                "url.accepted": {"boolValue": accepted}}
    if accepted:
        expected.update({"url.scheme": s("https"), "url.domain": s("example.test")})
    if name == "credentials":
        expected["url.port"] = {"intValue": "8443"}
    assert attrs == expected, (name, attrs)
    assert record["body"] == s("HTTP request")
    assert record["traceId"] == trace_id and record["spanId"] == span_id
assert "CANARY" not in text + Path("collector.log").read_text()
print("Verified nine records, selected components, correlation IDs, and canary absence")
```

Stop the test Collector with Ctrl+C afterward. The assertions check actual exported records, not just HTTP success. Successful cases must contain the expected host and typed port; failed or unsupported cases must contain no URL components. The whole-file scan also catches a credential surviving in a body, attribute copy, or diagnostic error.

These checks cover the stated access-log contract, not every place an application might store a secret. Keep the transformation ahead of exporters and persistent queues, test your producer's real field layout with fake credentials, and observe the false status count so silent parsing failures remain visible.
