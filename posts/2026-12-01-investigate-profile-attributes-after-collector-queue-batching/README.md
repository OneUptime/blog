# Investigate Profile Attribute Corruption After Collector Queue Batching

Author: [nawazdhandala](https://github.com/nawazdhandala)

Tags: OpenTelemetry, Collector, Profiling, Troubleshooting, OTLP

Description: Diagnose profile attribute corruption by comparing decoded resource and scope attributes across exporter queue batching, with a versioned local regression check.

A profile arrives with the wrong resource attribute keys after passing through a Collector gateway. The gateway's debug output looked correct, and its export succeeded. Neither observation proves that the serialized profile retained the same meaning.

Compare the same profile before and after serialization, using its profile ID and decoded attributes. Then change one batching setting at a time. This separates a producer problem, a Collector transformation, and a downstream interpretation problem without treating every changed dictionary index as corruption.

## Check the version before diagnosing the historical bug

[Issue 15084](https://github.com/open-telemetry/opentelemetry-collector/issues/15084) reported profile corruption on 0.149.0 after requests with different dictionaries were merged. Attribute keys could look correct in memory but resolve incorrectly after another serialization/deserialization cycle.

The [fix in PR 15134](https://github.com/open-telemetry/opentelemetry-collector/pull/15134) reindexed resolved resource and instrumentation-scope attribute keys during marshaling. It shipped in [Collector 0.151.0](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.151.0/CHANGELOG.md), not 0.150.0. A later dictionary-merging performance improvement appears separately in [0.162.0's changelog](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.162.0/CHANGELOG.md); that is a different fix.

The test here uses **upstream core Collector 0.166.0**. Its [reference handling](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/pdata/internal/otlp/profiles_dictionary.go) also clears resolved key indices and rejects conflicting literal/indexed keys. We verified preservation on that build; we did not reproduce corruption using an old executable. For vendor or custom builds, check their actual dependencies and backports.

## Compare meaning across the wire boundary

Profiles use a shared dictionary. Merging requests can legitimately reorder or replace dictionary indices. Compare resolved strings and values, not raw JSON equality or the numerical index of `service.name`.

```mermaid
flowchart LR
    A[Encoded profile A with dictionary A] --> U[Receiver decodes references]
    B[Encoded profile B with dictionary B] --> U
    U --> M[Queue batch merges dictionaries]
    M --> S[Exporter serializes new references]
    S --> D[Capture and decode exported request]
    D --> C[Compare attributes by profile ID]
```

Capture at least these boundaries:

| Boundary | Evidence to keep |
| --- | --- |
| Input to the suspected Collector | Profile IDs, resource/scope attributes, sample inventory, schema version |
| Export without queue batching | Decoded output using the same inputs and other settings |
| Export with queue batching | The same semantic comparison, plus evidence requests actually merged |
| Backend ingestion | Raw received data versus indexed/query results, where available |

Preserve attribute types and values. Sorting attributes is reasonable; silently converting every value to a string is not. For profiles split into fragments, compare their combined sample inventory by identity instead of requiring one output record per input profile.

## Run a small local comparison

This fixture uses two profiles with one sample each and deliberately different string-table layouts. Every dictionary table includes its required zero entry, as defined by the [profiles data model](https://github.com/open-telemetry/opentelemetry-proto/blob/main/opentelemetry/proto/profiles/v1development/profiles.proto). It exercises resource and scope attribute references, not real stack unwinding or profiling performance.

Create a fresh directory, use unused loopback ports, and save the following as `collector.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:25318
exporters:
  otlp_http/probe:
    profiles_endpoint: http://127.0.0.1:25319/v1development/profiles
    encoding: json
    compression: none
    retry_on_failure:
      enabled: false
    sending_queue:
      enabled: true
      num_consumers: 1
      sizer: items
      queue_size: 100
      batch:
        sizer: items
        min_size: 2
        max_size: 2
        flush_timeout: 2s
service:
  telemetry:
    metrics:
      level: none
  pipelines:
    profiles:
      receivers: [otlp]
      exporters: [otlp_http/probe]
```

In this version, [profile queue items](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/xexporterhelper/profiles.go) count **samples**, not profile records. Two one-sample requests meet this batch minimum. The [queue batching configuration](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/exporter/exporterhelper/README.md) remains separate from a pipeline `batch` processor; this fixture has no processors.

Save `capture.py` and run it in a terminal in that directory:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

class Capture(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_POST(self):
        body = self.rfile.read(int(self.headers['Content-Length']))
        with open('received.jsonl', 'ab') as output:
            output.write(body + b'\n')
        print('Captured profile export', flush=True)
        self.send_response(200)
        self.send_header('Content-Type', 'application/json')
        self.send_header('Content-Length', '2')
        self.end_headers()
        self.wfile.write(b'{}')

HTTPServer(('127.0.0.1', 25319), Capture).serve_forever()
```

In another terminal in the same directory, validate and start the Collector:

```bash
otelcol --version
otelcol validate --feature-gates=service.profilesSupport --config=collector.yaml
otelcol --feature-gates=service.profilesSupport --config=collector.yaml
```

Profiles remain experimental here. The pinned [OTLP receiver](https://github.com/open-telemetry/opentelemetry-collector/blob/v0.166.0/receiver/otlpreceiver/README.md#profiles-development-version) uses `/v1development/profiles` and supports its compiled development schema. This fixture explicitly sends development version `1`; an unsupported-version error is a compatibility problem before batching, not evidence of attribute corruption.

Save `send.py` and run it once after the receiver starts:

```python
import json
from pathlib import Path
from urllib.request import ProxyHandler, Request, build_opener

def profile(identity, service, extra_key, extra_value, marker, reverse=False):
    strings = ['', 'cpu', 'nanoseconds', 'service.name', service,
               extra_key, extra_value, 'scope.marker', marker]
    if reverse:
        strings = [''] + list(reversed(strings[1:]))
    def attribute(key, value):
        return {'keyStrindex': strings.index(key),
                'value': {'stringValueStrindex': strings.index(value)}}
    dictionary = {'stringTable': strings}
    for table in ['attributeTable', 'stackTable', 'locationTable',
                  'functionTable', 'mappingTable', 'linkTable']:
        dictionary[table] = [{}]
    return {'dictionary': dictionary, 'resourceProfiles': [{
        'resource': {'attributes': [attribute('service.name', service),
                                    attribute(extra_key, extra_value)]},
        'scopeProfiles': [{
            'scope': {'name': 'profile-fixture',
                      'attributes': [attribute('scope.marker', marker)]},
            'profiles': [{
                'profileId': identity,
                'sampleType': {'typeStrindex': strings.index('cpu'),
                               'unitStrindex': strings.index('nanoseconds')},
                'timeUnixNano': '1796121600000000000',
                'durationNano': '1000000000',
                'samples': [{'values': ['7']}],
            }],
        }],
    }]}

documents = [
    profile('1' * 32, 'checkout', 'deployment.environment.name', 'test', 'A'),
    profile('2' * 32, 'worker', 'host.name', 'host-b', 'B', reverse=True),
]
Path('input.json').write_text(json.dumps(documents))
opener = build_opener(ProxyHandler({}))
for document in documents:
    request = Request('http://127.0.0.1:25318/v1development/profiles',
                      data=json.dumps(document).encode(), headers={
                          'Content-Type': 'application/json',
                          'OTLP-Profiles-Development-Version': '1',
                      })
    with opener.open(request, timeout=3) as response:
        assert response.status == 200
        response.read()
```

Allow up to ten seconds for export, then stop the Collector and capture server with Ctrl-C. An HTTP 200 from the receiver confirms neither the expected merge nor preserved attributes. Inspect the captured data next.

## Decode the captured attributes before asserting equality

Save `compare.py` and run it. This comparator intentionally supports only the string attributes used by the fixture. It rejects conflicting `key`/`keyStrindex` fields, unsupported value shapes, and duplicate profile IDs rather than silently losing them.

```python
import json
from pathlib import Path

def snapshot(documents):
    result = {}
    for document in documents:
        strings = document['dictionary']['stringTable']
        def lookup(index):
            assert isinstance(index, int) and 0 <= index < len(strings)
            return strings[index]
        def attributes(entries):
            decoded = {}
            for entry in entries:
                literal_key = entry.get('key', '')
                key_index = entry.get('keyStrindex', 0)
                assert not (literal_key and key_index), 'Conflicting key and keyStrindex'
                key = literal_key if literal_key else lookup(key_index)
                value = entry['value']
                assert set(value) in ({'stringValue'}, {'stringValueStrindex'})
                text = (value['stringValue'] if 'stringValue' in value
                        else lookup(value['stringValueStrindex']))
                assert key not in decoded, 'Duplicate attribute key'
                decoded[key] = text
            return decoded
        for resource in document['resourceProfiles']:
            resource_attrs = attributes(resource['resource'].get('attributes', []))
            for scope in resource['scopeProfiles']:
                scope_attrs = attributes(scope['scope'].get('attributes', []))
                for profile in scope['profiles']:
                    identity = profile['profileId']
                    assert identity not in result, 'Duplicate profile ID'
                    result[identity] = {
                        'resource': resource_attrs,
                        'scope': scope_attrs,
                        'sample_values': [sample.get('values', [])
                                          for sample in profile['samples']],
                    }
    return result

before = json.loads(Path('input.json').read_text())
after = [json.loads(line) for line in Path('received.jsonl').read_text().splitlines()]
assert snapshot(before) == snapshot(after), 'Profile semantics changed'
print('Attributes and sample values matched; export requests:', len(after))
```

Repeat in a fresh directory with only the `sending_queue.batch` mapping removed. Keep the queue enabled and reuse identical inputs. On 0.166.0, the baseline produced two export requests; batching produced one request containing both profiles. Both preserved resource/scope attributes and sample values. Modified copies of the captured output with a changed resource key, scope key, profile ID, or missing profile all failed the comparison.

If the batching run still produces two requests, the flush timer may have fired before both arrived. Adjust the lab timing and demonstrate a merge before claiming to have tested cross-request batching. This fixture does not split a profile; its duplicate-ID assertion is not suitable unchanged for fragmented production profiles.

## Use the result to narrow the incident

```mermaid
flowchart TD
    I{Input attributes already wrong?} -->|Yes| P[Investigate producer or earlier hop]
    I -->|No| B{Baseline output differs?}
    B -->|Yes| S[Check serialization and other transformations]
    B -->|No| Q{Only batched output differs?}
    Q -->|Yes| R[Preserve versioned merge regression evidence]
    Q -->|No| D[Compare downstream decoding and indexing]
```

A failure only with batching narrows the investigation; it does not automatically identify issue 15084. Record the binary and dependency versions, actual queue settings, development-version header, sanitized input, serialized output, and the semantic mismatch.

The local result establishes preservation for this small JSON profile case on 0.166.0. It does not cover Kafka, persistent replay, every nested attribute type, profile splitting, or high-load behavior. For an older affected build, verify the relevant fix or backport and replay representative sanitized data in isolation. An upgrade can prevent recurrence; it cannot reconstruct attribute keys already corrupted in stored telemetry without an intact source copy.
