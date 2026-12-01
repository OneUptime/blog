# How to Prepend Journald SYSLOG_IDENTIFIER to Log Messages in Grafana Alloy

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Grafana Alloy, Grafana Loki, journald, Logging

Description: Preserve journald SYSLOG_IDENTIFIER before internal labels are removed, prepend it with a Loki template stage, and keep missing identifiers from damaging messages.

A journal entry can contain `SYSLOG_IDENTIFIER=backup-worker` while its `MESSAGE` contains only `completed 42 files`. When Alloy forwards the message field, the program name is not automatically part of the stored line.

The transformation you want is:

```text
MESSAGE:           completed 42 files
SYSLOG_IDENTIFIER: backup-worker

Stored line:       backup-worker: completed 42 files
```

Relabeling alone changes labels, not the line. Use source relabeling to preserve the identifier, then a template and output stage to rewrite the message.

## Preserve the field at the journal source

`loki.source.journal` creates internal journal labels and removes them before forwarding entries. `SYSLOG_IDENTIFIER` becomes `__journal_syslog_identifier`; `_SYSTEMD_UNIT` becomes `__journal__systemd_unit`, with an additional underscore because the original field starts with one.

Apply the rules through the source's `relabel_rules` argument. A separate downstream relabel component cannot recover a journal field already removed by the source. The [journal component reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.journal/) describes this boundary.

This complete pipeline preserves the identifier temporarily, writes the prefix, and removes that temporary stream label:

```alloy
loki.relabel "journal_fields" {
  forward_to = []

  rule {
    source_labels = ["__journal_syslog_identifier"]
    target_label  = "journal_identifier"
  }
  rule {
    source_labels = ["__journal__systemd_unit"]
    target_label  = "unit"
  }
}

loki.source.journal "system" {
  format_as_json = false
  labels        = {log_source = "journal", host = "edge-01"}
  relabel_rules = loki.relabel.journal_fields.rules
  forward_to    = [loki.process.journal_prefix.receiver]
}

loki.process "journal_prefix" {
  forward_to = [loki.write.central.receiver]

  stage.template {
    source   = "prefixed_message"
    template = "{{ if .journal_identifier }}{{ .journal_identifier }}: {{ end }}{{ .Entry }}"
  }
  stage.output {
    source = "prefixed_message"
  }
  stage.label_drop {
    values = ["journal_identifier"]
  }
}

loki.write "central" {
  endpoint {
    url = "https://logs.example.com/loki/api/v1/push"
  }
}
```

Replace the host identity and Loki endpoint, and configure authentication. The `loki.relabel` block has no forwarding destination because this pipeline uses its exported rules, not its receiver.

## Understand what each stage changes

With `format_as_json=false`, the incoming log line is the journal's `MESSAGE`. At the beginning of processing, Alloy copies incoming labels into the extracted-value map. The template can therefore reference `journal_identifier`; `.Entry` supplies the current log line. This behavior is visible in the versioned [pipeline implementation](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/loki/process/stages/pipeline.go) and [template implementation](https://github.com/grafana/alloy/blob/v1.22.0/internal/component/loki/process/stages/template.go).

The template creates an extracted value named `prefixed_message`. It does not change the emitted line until `stage.output` selects that value. Finally, `stage.label_drop` removes the temporary label without removing the prefix already written into the message. The remaining `unit` label supports filtering by service.

The condition around the identifier matters. A missing or empty identifier produces the original message, rather than a leading colon or a placeholder string. Existing punctuation, quotes, and newlines in the message remain part of the line. The pipeline does not change the journal timestamp.

Keep identifiers as stream labels only if their population is bounded and useful for queries. Some applications put instance-specific values there. Text in the message is searchable without making every distinct identifier a separate stream. The [processing-stage reference](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.process/) covers template, output, and label removal.

## Verify a real entry before changing the pipeline

On the Linux host, inspect an entry with JSON journal output and confirm the actual field names and values:

```bash
journalctl -u backup-worker.service -n 5 -o json --no-pager
```

If `SYSLOG_IDENTIFIER` is absent, decide whether to keep the message unchanged or explicitly choose another field such as `_COMM`. Do not assume the systemd unit name and syslog identifier are always identical.

After deploying, generate a fresh application log and query its host and source:

```logql
{log_source="journal", host="edge-01"} |= "completed 42 files"
```

Check the stored line, the `unit` label, and the absence of `journal_identifier` from the final stream labels. Existing stored entries are not rewritten by a configuration change.

## Diagnose empty output and double prefixes

If no journal entries arrive, check the Alloy service account's journal access and source metrics before changing the template. An apparently healthy component does not prove it has permission to read the journal. Follow the journal component's access instructions for your Linux installation.

If the result is `backup-worker: backup-worker: completed 42 files`, the application already put its name in `MESSAGE`, or the entry passed through the prefix stage twice. Inspect the original journal record and pipeline connections. Avoid a blanket regex that strips any leading word: legitimate messages can begin with a colon-delimited value.

Test present, missing, and empty identifiers, plus a multiline message. The transformation should preserve the content in every case; only the intended prefix and temporary label should change.
