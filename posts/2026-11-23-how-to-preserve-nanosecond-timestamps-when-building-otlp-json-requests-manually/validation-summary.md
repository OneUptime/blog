# Validation review

Status: validated

Post type: technical tutorial

Technologies: OpenTelemetry, OTLP, JSON, JavaScript, Timestamp

This publication retains the official-documentation review and focused checks recorded during drafting and recovery. The listed runtime checks cover their stated fixtures; they do not imply a production deployment test.

## Sources consulted

- https://opentelemetry.io/docs/specs/otlp/
- https://protobuf.dev/programming-guides/json/
- https://protobuf.dev/programming-guides/proto3/
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-proto/main/opentelemetry/proto/trace/v1/trace.proto
- https://tc39.es/ecma262/multipage/numbers-and-dates.html
- https://tc39.es/ecma262/multipage/structured-data.html#sec-serializejsonproperty
- https://nodejs.org/api/process.html#processhrtimebigint
- https://docs.python.org/3/library/time.html#time.time_ns
- https://raw.githubusercontent.com/open-telemetry/opentelemetry-collector-contrib/main/exporter/fileexporter/README.md
- https://tc39.es/ecma262/multipage/numbers-and-dates.html#sec-number.max_safe_integer

## Review and checks

- Read full README and applied substantive steps 1-3 of src/scripts/validate-posts.ts without executing that script.
- Independently browsed official OTLP/ProtoJSON/schema, ECMAScript, Node.js, Python and Collector file-exporter sources.
- Executed all three extracted JavaScript examples with bundled Node.js v24.22.3; node --check passed for each.
- Precision demonstration printed false, true, 1; generated request retained timestamp strings 1795392000123456789 and 1795392000123456790 with difference 1n.
- Independent Python JSON parse confirmed exact timestamp strings and one-nanosecond difference.
- Boundary checks accepted 0 and 2^64-1 and rejected -1, 2^64, Number and string inputs to unixNano; unconverted BigInt JSON serialization raised TypeError; exact seconds-plus-remainder combination matched fixture.
- bash -n passed for curl block; curl --help all confirmed all used flags.
- Title, description and tags agree with writer manifest; new post directory contains only README.md.
- Confirmed exact scope H1, existing Tags.md tags, balanced code fences, and new README-only target.
- Executed all three JavaScript examples using bundled Node.js v24.22.3 in [local validation fixture] Precision-loss demo returned false, true, 1 as documented.
- Executed full request builder with JSON round-trip assertions. Timestamp strings remained 1795392000123456789 and 1795392000123456790 with exact difference 1n.
- Additional unsigned-64 boundary assertions passed for 0 and 2^64-1; negative, 2^64, and Number inputs rejected.
- Independently parsed generated request with Python; checked exact strings, integer difference, and trace/span ID lengths.
- bash -n passed for curl example; git diff --no-index --check passed for README whitespace.
- No Collector or network ingestion test was performed. Curl/receiver capture examples are documented procedures only; no deployments or remote mutations were executed.

## Limitations

- No live Collector ingestion, exporter file capture, or backend round-trip was performed; these remain documented verification procedures.
- No clock resolution, accuracy or synchronization measurements were performed.
- No npm validation command, validation artifacts, social image, catalog edit, Todo edit or commit was created.

## Publication formatting

The final README metadata is synchronized with Blogs.json. Publication edits shorten overlong metadata, normalize quotes and em dashes where required, use absolute URLs for OneUptime article links, and identify JSON Lines output accurately.

README SHA-256: `c4b43cd5fcf886b889d4eaaf0287648107c6b09c761399a5e316d72162652520`
