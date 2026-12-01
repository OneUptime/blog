# How to Fix Graylog Missing Host Errors by Mapping Fluent Bit GELF Fields

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Graylog, Logging

Description: Map real Fluent Bit record fields to GELF host and short_message, distinguish destination settings from source identity, and verify the result in Graylog.

When a GELF pipeline reports a missing host, check the output mapping before changing the Graylog server address. Fluent Bit's `host` setting identifies the destination server. `gelf_host_key` identifies a field inside each record whose value supplies the GELF source identity.

The distinction matters even when a message is accepted. The portable GELF 1.1 specification requires `host`, but the current Graylog 7.2 documentation describes its decoder as accepting an absent host. A warning or rejection can therefore depend on the version and processing path. Map the field explicitly so the payload has the intended source rather than relying on fallback behavior. See Graylog's [GELF format and ingest behavior](https://go2docs.graylog.org/current/getting_in_log_data/gelf_format.html).

## Map keys to values, not values to keys

Suppose Fluent Bit receives this record:

```json
{
  "origin_host": "edge-gateway-01",
  "summary": "gelf-mapping-test-001",
  "severity": 6,
  "event_seconds": 1795834800.125
}
```

These settings have different jobs:

| Setting | Example | Meaning |
|---|---|---|
| `host` | `127.0.0.1` | Graylog destination address for this local lab |
| `gelf_host_key` | `origin_host` | Read `edge-gateway-01` from the record |
| `gelf_short_message_key` | `summary` | Read the descriptive message from the record |

Setting `gelf_host_key: edge-gateway-01` would ask Fluent Bit to find a field literally named `edge-gateway-01`. It does not assign that string as a constant hostname. The [GELF output reference](https://docs.fluentbit.io/manual/data-pipeline/outputs/gelf) documents the mapping options.

## Test a complete, known record

Create a GELF TCP input in your local Graylog test environment, listening on an address and port reachable from Fluent Bit. The example assumes both processes can communicate through `127.0.0.1:12201`. When they run in separate containers or hosts, replace that address with the actual destination; loopback refers to the environment running Fluent Bit.

Save this as `fluent-bit.yaml`:

```yaml
service:
  flush: 1

pipeline:
  inputs:
    - name: dummy
      tag: gelf.lab
      samples: 1
      dummy: '{"origin_host":"edge-gateway-01","summary":"gelf-mapping-test-001","severity":6,"event_seconds":1795834800.125}'

  outputs:
    - name: stdout
      match: gelf.lab
      format: json_lines
      json_date_key: false

    - name: gelf
      match: gelf.lab
      host: 127.0.0.1
      port: 12201
      mode: tcp
      gelf_host_key: origin_host
      gelf_short_message_key: summary
      gelf_level_key: severity
      gelf_timestamp_key: event_seconds
```

The [Dummy input](https://docs.fluentbit.io/manual/data-pipeline/inputs/dummy) emits the fixture once. Stdout provides a view of the record before GELF serialization, while the second output sends it to Graylog. Fluent Bit supplies the GELF version field.

Run the configuration:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

Stop the process after verifying delivery. Keep the Graylog input protocol aligned with `mode`: a GELF TCP output cannot send to a UDP or HTTP input just because the port number looks familiar. Graylog's [input configuration documentation](https://go2docs.graylog.org/current/getting_in_log_data/gelf.html) covers its listener choices.

## Verify the required fields and their types

Both GELF `host` and `short_message` are strings in the specification. Check that the selected fields exist after all preceding filters, contain useful nonblank strings, and have not become nested objects.

For example, parsing a Docker `log` string into an object changes what `gelf_short_message_key: log` would select. Choose a descriptive string field from the parsed result, or retain a suitable raw string. Do not assume that selecting an object automatically creates the message text you intended.

The fixture maps severity `6` using the syslog numeric range of zero through seven. Its timestamp is Unix seconds with a fractional part. A millisecond value needs conversion before it can serve as GELF seconds; otherwise the numerical value represents a very different date.

Inspect the stdout record, then find `gelf-mapping-test-001` in Graylog using an absolute time range that includes 28 November 2026 at 03:00 UTC. The fixture is deliberately timestamped, so a narrow “last five minutes” search may miss it. Confirm the stored source corresponds to `edge-gateway-01` and inspect any input source override or pipeline rule that changes it.

## Trace failures to the first missing field

If the required record key is already absent in stdout, fix the input or earlier transformation. If stdout contains it, compare the exact configured key name and type with the GELF output mapping. The [Fluent Bit serializer](https://github.com/fluent/fluent-bit/blob/v5.1.4/src/flb_pack_gelf.c) performs these field-name mappings; a destination address cannot supply a missing record field.

Preserve the original device or application identity when forwarding records through a central collector. Assigning the collector's hostname to every record can produce a valid payload while obscuring which source generated the event. The final check is a known message with the correct source, message text, severity, and timestamp at the destination.
