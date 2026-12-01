# How to Capture the Sender IP for Syslog Devices That Omit Hostnames in Fluent Bit

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, Syslog, Logging

Description: Add the observed network source address to Fluent Bit syslog records, test messages with a missing hostname, and preserve the distinction between devices and forwarding peers.

A syslog message may contain useful event text but no usable hostname. You can still capture the network peer that delivered it to Fluent Bit. The Syslog input's `source_address_key` adds that observed address to a field you choose.

Keep it separate from the hostname supplied inside the message. These values answer different questions, especially when logs travel through a relay or NAT gateway.

## Preserve both the message and the transport evidence

In [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424.html#section-6.2.4), the hostname can be `-`, the NILVALUE marker, when the sender cannot provide it. That does not mean a UDP datagram arrived without a source address.

Use separate fields for these observations:

| Field | Meaning |
|---|---|
| Parsed `host` | Hostname value carried in the syslog message |
| `transport_peer` | Source address observed by Fluent Bit's network input |
| `syslog_raw` | Original message retained for parsing diagnostics |

The [Syslog input reference](https://docs.fluentbit.io/manual/data-pipeline/inputs/syslog) documents `source_address_key`, `raw_message_key`, transport selection, and parser loading.

## Start with a loopback listener

Save this as `fluent-bit.yaml`. Set `parsers_file` to the real parsers file shipped with your Fluent Bit installation; `/etc/fluent-bit/parsers.conf` is an example path, not a universal location. That file must define `syslog-rfc5424`.

```yaml
service:
  flush: 1
  parsers_file: /etc/fluent-bit/parsers.conf

pipeline:
  inputs:
    - name: syslog
      tag: syslog.lab
      mode: udp
      listen: 127.0.0.1
      port: 5514
      parser: syslog-rfc5424
      source_address_key: transport_peer
      raw_message_key: syslog_raw

  outputs:
    - name: stdout
      match: syslog.lab
      format: json_lines
      json_date_key: false
```

Network mode is explicit because the plugin's default mode is a Unix datagram socket. This example binds only to loopback and uses an unprivileged port. The source-address field is useful for network transports; a local Unix socket is a different transport boundary.

Check the configuration and start the listener:

```bash
fluent-bit --dry-run -c "$PWD/fluent-bit.yaml"
fluent-bit -c "$PWD/fluent-bit.yaml"
```

If Fluent Bit reports an unknown parser, fix parser-file loading before changing message fields. The upstream [parser definitions](https://github.com/fluent/fluent-bit/blob/v5.1.4/conf/parsers.conf) show the named RFC 5424 parser and its expected header layout.

## Send a message with no hostname

From another terminal, run this Python example while the listener is active:

```python
import socket

message = (
    "<14>1 2026-11-28T03:00:00.000Z - edge 123 ID47 - "
    "sender-test-001"
)
with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.sendto(message.encode("utf-8"), ("127.0.0.1", 5514))
```

The hostname position is `-`; the message body contains a unique marker. The [Python socket documentation](https://docs.python.org/3/library/socket.html#socket.socket.sendto) describes sending bytes to a destination address with `sendto`.

Find `sender-test-001` in the [stdout output](https://docs.fluentbit.io/manual/data-pipeline/outputs/standard-output). Check the raw message, the parsed `host`, and the new `transport_peer` field. The peer should identify the loopback sender in this test. Inspect its actual formatting on your release before treating it as a bare IP string or splitting it into address and port; IPv6 makes naive colon splitting particularly fragile.

A successful `sendto` only confirms local transmission, so verify the collected record as well. Stop the foreground listener with Ctrl-C when the test is complete.

## Interpret the address at the correct boundary

When a device sends directly to the collector, the observed peer can help associate the event with that device's network address. When a relay forwards it, Fluent Bit observes the relay. NAT can similarly replace the source address visible at the collector.

If you need the original device identity across a relay, preserve the relay's original-source metadata or a reliable identifier in the message. Adding `source_address_key` at the final hop cannot reconstruct information removed earlier.

For the real deployment, bind the intended interface and confirm the network path with one known device. Compare its collector-side source address with the relay and NAT topology. Keep the parsed hostname and transport peer available together so an absent or misleading hostname does not erase the evidence of where the message actually entered your pipeline.
