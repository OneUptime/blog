# How to Percent-Encode Commas and Equals Signs in OTEL_RESOURCE_ATTRIBUTES

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, Configuration

Description: Encode resource attribute delimiters correctly, avoid double encoding, and verify the values your OpenTelemetry SDK actually detects.

A release label such as `blue,green` can look correct in a deployment manifest and still arrive incorrectly in telemetry. The problem is that `OTEL_RESOURCE_ATTRIBUTES` has its own grammar: commas separate attributes, and equals signs separate keys from values. Quoting the environment variable protects it from the shell; it does not change how the SDK parses its contents.

The resource specification requires commas and equals signs **inside keys or values** to be percent-encoded. The separators between entries remain literal. Environment-provided values are strings, even when they resemble numbers or booleans. [Resource SDK environment-variable format](https://opentelemetry.io/docs/specs/otel/resource/sdk/#specifying-resource-information-via-an-environment-variable).

## Encode the value, then assemble the list

Suppose the intended attributes are:

| Attribute | Intended value | Encoded value |
| --- | --- | --- |
| `myorg.release.channels` | `blue,green` | `blue%2Cgreen` |
| `myorg.routing.rule` | `zone=east` | `zone%3Deast` |
| `myorg.release.note` | `100% ready` | `100%25%20ready` |

In a shell, set the resulting list like this:

```bash
export OTEL_RESOURCE_ATTRIBUTES='myorg.release.channels=blue%2Cgreen,myorg.routing.rule=zone%3Deast,myorg.release.note=100%25%20ready'
```

The three `=` signs that introduce values and the two commas between entries are still present. Encoding the entire completed list would also encode those structural separators, leaving the detector unable to identify the original pairs.

A literal percent sign becomes `%25`. This matters when the raw text already contains something that resembles an escape sequence: an intended literal `%2C` must be sent as `%252C`, so one decoding pass produces `%2C`, not a comma. Percent encoding is a representation of text, not encryption. [URI percent-encoding rules](https://www.rfc-editor.org/rfc/rfc3986#section-2.1).

## Generate configuration from raw strings

For generated deployment configuration, keep raw values in one place and encode them at the final boundary. Save this example as `resource.json`:

```json
{
  "myorg.release.channels": "blue,green",
  "myorg.routing.rule": "zone=east",
  "myorg.release.note": "100% ready"
}
```

Save the following as `encode-resource.py`. It deliberately requires string values instead of silently changing their types:

```python
import json
import sys
from urllib.parse import quote

attributes = json.load(sys.stdin)
if not isinstance(attributes, dict):
    raise ValueError("Expected a JSON object")

pairs = []
for key, value in attributes.items():
    if not isinstance(key, str) or not key or not isinstance(value, str):
        raise ValueError("Resource keys must be nonempty strings; values must be strings")
    pairs.append(f"{quote(key, safe='')}={quote(value, safe='')}")

print(",".join(pairs))
```

Run `python3 encode-resource.py < resource.json`. Its output should match the value in the earlier shell example. Python's `quote` uses percent encoding and encodes Unicode using UTF-8 by default. Use it rather than `quote_plus`, whose space-to-plus conversion belongs to form encoding. [Python quoting functions](https://docs.python.org/3/library/urllib.parse.html#url-quoting).

The specification also applies encoding to keys. In practice, conventional dotted keys such as those above are easier to operate across SDK releases. If you need delimiters in a key, add that exact key to a compatibility test for each deployed SDK; do not infer support from a successful value-only test.

Avoid feeding the encoder an already encoded configuration. Otherwise `blue%2Cgreen` becomes `blue%252Cgreen`, and the detected value contains the escape text instead of the intended comma.

## Verify the SDK's decoded resource

Inspecting the environment variable only verifies delivery of the encoded string. Run a detector check in the application's Python environment, where `opentelemetry-sdk` is installed, after setting the variable above:

```python
from opentelemetry.sdk.resources import OTELResourceDetector

expected = {
    "myorg.release.channels": "blue,green",
    "myorg.routing.rule": "zone=east",
    "myorg.release.note": "100% ready",
}
actual = OTELResourceDetector().detect().attributes

for key, value in expected.items():
    assert actual.get(key) == value, (key, actual.get(key))
print({key: actual[key] for key in expected})
```

This check passed with Python SDK 1.39.0. It tests the detector, not whether your application's provider includes that detector or whether a backend stores the attributes. Python's implementation splits the pairs and percent-decodes their values. [Official detector implementation](https://opentelemetry-python.readthedocs.io/en/latest/_modules/opentelemetry/sdk/resources.html#OTELResourceDetector).

Finally, restart the application with the intended configuration and inspect a newly exported resource. If the detector check succeeds but telemetry differs, check provider configuration and later resource merges. If the detector fails, reduce the input to one pair and add entries back individually. Do not depend on malformed input being partly retained: error handling can differ by SDK and version, and the specification recommends discarding the entire variable on a decoding error. The current JavaScript parser, for example, explicitly rejects malformed pairs. [JavaScript resource-attribute parser](https://github.com/open-telemetry/opentelemetry-js/blob/main/packages/opentelemetry-resources/src/detectors/ResourceAttributesEnvDetector.ts).
