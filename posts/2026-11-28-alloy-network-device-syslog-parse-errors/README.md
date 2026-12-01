# How to Diagnose Network-Device Syslog Messages That Grafana Alloy Receives but Cannot Parse

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Syslog, Troubleshooting

Description: Separate syslog transport, framing, header parsing, and Loki delivery failures when network-device logs reach Grafana Alloy but disappear.

Packets arriving on the collector do not prove that Alloy produced a log entry. A switch can connect successfully, send a proprietary header, and have every message rejected before any `loki.process` stage runs. Diagnose the boundary where the record disappears before changing the rest of your pipeline.

## Establish a small, observable receiver

Use an isolated listener on a high port and a local echo receiver. This example is for plaintext testing on the same host; keep the production listener's TLS and network restrictions intact.

```alloy
loki.source.syslog "probe" {
  listener {
    address       = "127.0.0.1:15514"
    protocol      = "tcp"
    syslog_format = "rfc5424"
    labels        = { job = "syslog-probe" }
  }
  forward_to = [loki.echo.probe.receiver]
}

loki.echo "probe" {}
```

Validate the file before running it:

```bash
alloy validate /tmp/syslog-probe.alloy
alloy run --server.http.listen-addr=127.0.0.1:12346 /tmp/syslog-probe.alloy
```

Run a separate diagnostic process with its own storage directory if your configuration uses persistent components. Echo prints received entries, so use a sanitized sample without customer data.

The [syslog component reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.syslog/) documents three useful counters: `loki_source_syslog_parsing_errors_total`, `loki_source_syslog_entries_total`, and `loki_source_syslog_empty_messages_total`. Compare their changes around one test, rather than interpreting a lifetime total. The component's healthy status alone does not confirm that messages parse.

## Prove the expected format works

Send a controlled RFC5424 message over a newline-delimited TCP connection:

```python
import socket

message = (
    b"<134>1 2026-11-28T12:00:00Z switch-test links - LINK01 - "
    b"interface test-port is up\n"
)
with socket.create_connection(("127.0.0.1", 15514), timeout=3) as connection:
    connection.sendall(message)
```

In [RFC5424](https://www.rfc-editor.org/rfc/rfc5424), the priority is followed by the version, timestamp, hostname, application name, process ID, message ID, and structured-data field. The two `-` values in this sample stand in for an absent process ID and structured data. Omitting a placeholder shifts the remainder of the header and can make a plausible-looking line invalid.

A legacy record such as the following needs an RFC3164 listener instead:

```text
<134>Nov 28 12:00:00 switch-test links: interface test-port is up
```

Change only `syslog_format` when testing this second sample. Keep the transport unchanged so that the experiment has one variable. A fleet using both formats is easier to diagnose with separate listener ports and explicit device assignments.

## Compare the actual bytes

Capture a short, authorized sample at the receiver. On Linux, a plaintext test listener can be inspected with:

```bash
sudo tcpdump -ni any -s0 -c 10 -XX 'tcp port 15514'
```

A packet capture is a transport observation. TCP segments need reassembly before you treat them as complete messages. For TLS, inspect a sanitized sender-side sample or reproduce on the isolated listener instead of expecting readable payloads in the capture.

Check these differences against the controlled message:

- Does the record start with `<PRI>`, or with a vendor sequence number?
- Is an RFC5424 version present, and are missing header fields represented correctly?
- Does the sender include the delimiter its TCP framing method requires?
- Is the record larger than the configured receiver limit?

[RFC6587](https://www.rfc-editor.org/rfc/rfc6587) describes octet-counting and delimiter-based framing. An octet count measures bytes, not characters. An incorrect count can combine records or leave the receiver waiting for more data. UDP has datagram boundaries; switching to TCP without checking framing can introduce a different failure.

## Deal with vendor extensions deliberately

Alloy's current reference documents experimental `rfc3164_cisco_components` options for Cisco extensions and an experimental `raw` format. Match Cisco options to the actual device output; enabling every option is not automatic format detection. Check your installed Alloy version before adopting these options, and use `--stability.level=experimental` only when intentionally enabling the documented experimental features.

A downstream regular expression cannot repair a header that the syslog source already rejected. For unsupported formats, normalize messages in a syslog relay, change the device's output format, or deliberately use the supported raw path and parse its output. Test a captured sample before deploying any of those changes.

## Reconnect the delivery path

Once echo receives the expected message, restore the production forwarding receiver and check Loki delivery separately. A rising successful-entry counter with missing Loki results points beyond header parsing: inspect write errors, tenant selection, labels, and the query time range.

If you want the device hostname as a Loki label, preserve the internal `__syslog_message_hostname` through the source's `relabel_rules`; internal labels are removed before forwarding. Keep a stable `job` label during diagnosis so that a missing optional header cannot make your query invisible. Finish with one identifiable device event and verify its parsed body, timestamp, labels, and backend arrival.
