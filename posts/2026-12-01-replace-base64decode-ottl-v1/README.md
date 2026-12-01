# Replace Base64Decode When Upgrading OTTL to v1

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, OpenTelemetry Collector, OTTL, Log Processing, Troubleshooting

Description: Migrate Base64Decode to Decode in OTTL, choose the correct alphabet and padding, and verify text output, errors, and binary-data boundaries.

For a Base64-encoded UTF-8 log body, replace `Base64Decode(log.body)` with `Decode(log.body, "base64")`:

```text
Before: set(log.body, Base64Decode(log.body))
After:  set(log.body, Decode(log.body, "base64"))
```

The important distinction is the release boundary. Collector Contrib **0.161.0** removed the deprecated converter, as recorded in the [release changelog](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/CHANGELOG.md#v01610). The [OTTL v1 announcement](https://opentelemetry.io/blog/2026/ottl-v1/) places the stable OTTL milestone at Contrib **0.164.0**. The removal therefore predates that milestone; this walkthrough validates the migration on **Contrib 0.166.0**.

## Fix the Function Name Before Debugging Data

Search the configuration you deploy, including included YAML files:

```bash
rg -n 'Base64Decode' --glob '*.yaml' --glob '*.yml' .
```

An old call fails configuration validation on the tested binary with:

```text
undefined function "Base64Decode"
```

`error_mode: ignore` cannot suppress that failure. It controls errors while executing valid statements, not an unknown function name during parsing. The removal and replacement are documented in [PR 50875](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/50875).

Do not change the encoding variant merely to make an input decode. Choose the variant that matches the producer's actual format.

## Match the Alphabet and Padding

The released [`Decode(target, encoding)` converter](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/README.md#decode) supports these four Base64 forms. Each example below decodes to `Go?/Z~x`:

| Encoding argument | Example input | Format |
|---|---|---|
| `"base64"` | `R28/L1p+eA==` | Standard alphabet, padding when required |
| `"base64-raw"` | `R28/L1p+eA` | Standard alphabet, no padding |
| `"base64-url"` | `R28_L1p-eA==` | URL-safe alphabet, padding when required |
| `"base64-raw-url"` | `R28_L1p-eA` | URL-safe alphabet, no padding |

A padded decoder can accept an input without `=` when its length requires no padding. Conversely, removing required padding is an error. A raw decoder rejects padding characters. The [implementation](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/pkg/ottl/ottlfuncs/func_decode.go) selects the corresponding Go encoding directly.

Go's [Base64 decoder](https://pkg.go.dev/encoding/base64#Encoding.DecodeString) ignores carriage returns and newlines. That does not mean it ignores arbitrary whitespace: a trailing space failed in the local test. Avoid silently trimming or switching alphabets unless the producer contract calls for that normalization.

## Treat the Result as a String

`Decode` accepts encoded strings and byte arrays, but its Base64 implementation returns a **string** in both cases. A byte-array input does not request a byte-array result. The removed converter also returned a string, so the migration does not introduce a binary-output API.

```mermaid
flowchart LR
    A[Base64 text string] --> D[Decode with selected encoding]
    B[Bytes containing Base64 characters] --> D
    D --> S[Decoded string]
    S --> T{Producer guarantees UTF-8 text?}
    T -->|Yes| E[Use as a text body]
    T -->|No| F[Keep encoded data or produce an OTLP bytes value upstream]
```

In OTLP JSON, `bytesValue` itself uses a Base64 representation for transport, as defined by [ProtoJSON](https://protobuf.dev/programming-guides/json/). The receiver already removes that transport encoding. Apply `Decode(..., "base64")` only when the resulting field still contains Base64-encoded application data.

The converter does not validate decoded UTF-8. A separate test decoded `//4=` into the byte sequence `FF FE` held inside a Go string. Re-encoding that string returned `//4=`, but this release's JSON file exporter wrote the invalid UTF-8 bytes inside `stringValue`; a strict UTF-8 reader then failed. That is an observed result for this exporter, not a promise that every destination rejects, replaces, or preserves such data.

For arbitrary binary payloads, retain the encoded string or decode at a producer that can emit an actual OTLP bytes value. Base64 is an encoding, not encryption or redaction.

## Make Runtime Failures Visible

**Use this body-rewrite recipe only when the producer guarantees that successful decoding yields UTF-8 text.** `IsString(log.body)` checks the encoded input's type, not the decoded bytes. The `base64.decoded` flag below reports only whether Base64 decoding succeeded. Reserve that attribute for this processor; the example deliberately overwrites it.

Create a fresh scratch directory and save this as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:24818

processors:
  transform/base64:
    error_mode: ignore
    log_statements:
      - context: log
        statements:
          - set(log.attributes["base64.decoded"], false)
          - set(log.cache["decoded"], Decode(log.body, "base64")) where IsString(log.body)
          - set(log.body, log.cache["decoded"]) where IsString(log.cache["decoded"])
          - set(log.attributes["base64.decoded"], true) where IsString(log.cache["decoded"])

exporters:
  file:
    path: ./out.jsonl
    flush_interval: 100ms

service:
  telemetry:
    metrics:
      level: none
  pipelines:
    logs:
      receivers: [otlp]
      processors: [transform/base64]
      exporters: [file]
```

A successful decode replaces the body. A malformed encoded string leaves the original body in place and retains a false flag. An empty encoded string successfully becomes an empty decoded string; testing its length would incorrectly classify that success as failure.

The statements share an ordinary cache inside one log-context group. That gives each record its own intermediate value. The string guard deliberately skips integer and bytes bodies; it does not imply that the converter itself rejects bytes.

```mermaid
flowchart TD
    A[Original log body] --> B[Set decoded flag false]
    B --> C{Body is a string?}
    C -->|No| K[Keep original body]
    C -->|Yes| D[Decode standard Base64]
    D -->|Error under ignore| K
    D -->|Success including empty text| E[Replace body and set flag true]
    K --> F[Export record]
    E --> F
```

The [transform processor error policies](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.166.0/processor/transformprocessor/README.md#general-config) define the alternatives. `ignore` logs an execution error and continues; `silent` continues without that log. `propagate` returns an error up the pipeline and can lose the payload. None of these choices automatically quarantines just the bad record. The example's explicit flag makes retained failures queryable.

## Run a Small Migration Fixture

Validate and start the pinned Collector from the scratch directory:

```bash
otelcol-contrib validate --config=collector.yaml
otelcol-contrib --config=collector.yaml
```

Save this as `send.py`. The test includes valid text, Unicode, empty input, line breaks, malformed padding/alphabet/suffixes, and non-string bodies:

```python
import base64
import json
from pathlib import Path
from urllib.request import Request, ProxyHandler, build_opener

def text(value):
    return {"stringValue": value}

# Each tuple is input body, expected output body, expected success flag.
cases = {
    "text": (text("aGVsbG8="), text("hello"), True),
    "unicode": (text(base64.b64encode("café ✓".encode()).decode()), text("café ✓"), True),
    "empty": (text(""), text(""), True),
    "line_break": (text("aGVs\r\nbG8="), text("hello"), True),
    "missing_padding": (text("aGVsbG8"), text("aGVsbG8"), False),
    "wrong_alphabet": (text("R28_L1p-eA=="), text("R28_L1p-eA=="), False),
    "bad_suffix": (text("aGVsbG8=!"), text("aGVsbG8=!"), False),
    "trailing_space": (text("aGVsbG8= "), text("aGVsbG8= "), False),
    "integer": ({"intValue": "42"}, {"intValue": "42"}, False),
    "bytes": ({"bytesValue": "YUdWc2JHOD0="}, {"bytesValue": "YUdWc2JHOD0="}, False),
}
records = []
for index, (name, (body, _, _)) in enumerate(cases.items(), 1):
    records.append({
        "body": body,
        "attributes": [{"key": "case", "value": text(name)}],
        "timeUnixNano": str(1796126400000000000 + index),
        "traceId": "11111111111111111111111111111111",
        "spanId": format(index, "016x"),
    })
payload = {"resourceLogs": [{"scopeLogs": [{"logRecords": records}]}]}
Path("inputs.json").write_text(json.dumps({"records": records, "cases": cases}))
request = Request("http://127.0.0.1:24818/v1/logs", json.dumps(payload).encode(),
                  {"Content-Type": "application/json"})
with build_opener(ProxyHandler({})).open(request, timeout=10) as response:
    print(response.status, response.read().decode())
```

```bash
python3 send.py
```

After the response, stop this disposable Collector gracefully with Ctrl-C and wait for it to exit so the file exporter flushes. Save this as `verify.py` and run it in the same directory:

```python
import copy
import json
from pathlib import Path

def index(records):
    result = {}
    for record in records:
        row = copy.deepcopy(record)
        keys = [attribute["key"] for attribute in row["attributes"]]
        assert len(keys) == len(set(keys)), ("duplicate attribute", keys)
        row["attributes"] = {a["key"]: a["value"] for a in row["attributes"]}
        case = row["attributes"]["case"]["stringValue"]
        assert case not in result, ("duplicate record", case)
        result[case] = row
    return result

inputs = json.loads(Path("inputs.json").read_text())
expected = index(inputs["records"])
for case, (_, body, success) in inputs["cases"].items():
    expected[case]["body"] = body
    expected[case]["attributes"]["base64.decoded"] = {"boolValue": success}
records = [record for line in Path("out.jsonl").read_text().splitlines()
           for resource in json.loads(line)["resourceLogs"]
           for scope in resource["scopeLogs"] for record in scope["logRecords"]]
assert index(records) == expected
assert len(records) == 10
print("PASS: ten records have the expected bodies, OTLP types, flags, and identities")
```

```bash
python3 verify.py
```

The ten-record fixture passed on 0.166.0. Four malformed strings produced runtime errors; the integer and bytes cases were skipped. Even a valid decoded prefix followed by an invalid suffix left the original body intact. The verifier compares exact OTLP body kinds, boolean flags, attributes, timestamps, and trace/span IDs, rather than relying on HTTP success.

Separate local controls verified all four encoding variants and confirmed that bytes containing Base64 characters produce `stringValue` output when decoded without the text-only guard. No real backend was used. Repeat the fixture with your producer's actual formats and downstream exporter before deploying the upgraded configuration.
