# How to Validate Alertmanager Matcher Quoting Before Enabling UTF-8 Strict Mode

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Alertmanager, Prometheus, Alerting, OpenTelemetry, Observability

Description: Validate Alertmanager matcher quoting, backslash escapes, YAML wrappers, and API filters before enabling --enable-feature=utf8-strict-mode.

You turn on `--enable-feature=utf8-strict-mode` in Alertmanager to align with Prometheus 3.x and OpenTelemetry dotted label names like `service.name`, `host.name`, and `k8s.namespace.name`. Your CI pipeline ran `amtool check-config alertmanager.yml` and printed `SUCCESS` with exit code `0`. Then you roll out the flag and hit one of three failures in production:

1. Alertmanager crashes on startup or rejects `/-/reload` with HTTP `500` and `alertmanager_config_last_reload_successful 0`:
   ```text
   level=ERROR source=main.go:234 msg="alertmanager exited with error" err="error loading configuration file: 6:16: \"foo\\.bar\": invalid input"
   ```
2. Existing scripts or dashboards calling `/api/v2/alerts?filter=...` or `/api/v2/silences?filter=...` suddenly get `HTTP 400 Bad Request` on matchers that worked yesterday.
3. Worst of all, Alertmanager starts cleanly with **zero errors and zero warnings**, yet critical alerts silently drop to your default catch-all receiver because Go string unescaping reinterpreted `\b` inside a double-quoted regex from an RE2 word boundary into an ASCII backspace (`0x08`).

All three happen because plain `amtool check-config` runs in **fallback mode** by default, while `--enable-feature=utf8-strict-mode` turns off the fallback parser and removes the safety net that was detecting parser disagreements.

This guide walks through the exact UTF-8 matcher grammar in **Alertmanager `v0.35.1`** (and **Prometheus Operator `v0.95.2`**), shows every quoting and escaping trap verified against live containers, and gives you a two-pass pre-flight validator script that catches both hard parse failures and silent semantic changes before you flip the flag.

## How Alertmanager's Three Matcher Parser Modes Actually Work

Since Alertmanager `v0.27.0`, matcher parsing has been controlled by `--enable-feature` in [`featurecontrol/featurecontrol.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/featurecontrol/featurecontrol.go) (lines 27-28 and 169-194) and wired into the parser registry via `compat.InitFromFlags` in [`matcher/compat/parse.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/matcher/compat/parse.go) (line 59).

Even as of **Alertmanager `v0.35.1`**, the default mode when `--enable-feature` is empty is still **fallback mode**, not `utf8-strict-mode`. Enabling both `classic-mode` and `utf8-strict-mode` fails immediately on startup with `cannot have both classic and UTF-8 modes enabled`.

```mermaid
flowchart TD
    A["Incoming matcher string (config, /api/v2 filter, or amtool CLI)"] --> B{"--enable-feature flag"}
    B -- "classic-mode" --> C["Classic parser (pkg/labels)"]
    C --> C1["Valid ASCII label name and tolerant escapes -> OK"]
    C --> C2["Dotted or UTF-8 label name -> Parse Error"]

    B -- "Default (empty): fallback mode" --> D["Run BOTH UTF-8 parser AND classic parser"]
    D --> D1{"UTF-8 parser succeeds?"}
    D1 -- "No" --> D2{"Classic parser succeeds?"}
    D2 -- "No" --> D3["Return classic error (hard fail)"]
    D2 -- "Yes" --> D4["Log WARN: incompatible input + suggestion; return classic result"]
    D1 -- "Yes" --> D5{"Classic succeeds AND results differ?"}
    D5 -- "Yes" --> D6["Log WARN: Matchers input has disagreement; return classic result"]
    D5 -- "No" --> D7["Return UTF-8 result cleanly"]

    B -- "utf8-strict-mode" --> E["UTF-8 parser ONLY (matcher/parse)"]
    E --> E1{"Valid UTF-8 grammar and Go strconv.Unquote?"}
    E1 -- "No" --> E2["Hard fail: startup crash, /-/reload 500, or API 400"]
    E1 -- "Yes" --> E3["Return UTF-8 result (no disagreement check!)"]
```

Two details in `matcher/compat/parse.go` surprise operators during migration:

1. **There is no fallback-parse Prometheus counter metric in `v0.35.1`.** Inspecting `/metrics` on `quay.io/prometheus/alertmanager:v0.35.1` shows `alertmanager_config_last_reload_successful` and `alertmanager_silences_matcher_compile_errors_total`, but no counter for fallback parser hits. The only runtime signal before switching to strict mode is structured `level=WARN` log lines emitted by `matcher/compat/parse.go` with `origin=config`, `origin=api`, or `origin=cli`.
2. **Fallback mode checks for silent disagreement (`FallbackMatchersParser`, line 183).** When an input parses in *both* parsers (`nErr == nil` and `cErr == nil`), Alertmanager runs `!reflect.DeepEqual(nMatchers, labels.Matchers(cMatchers))`. If the two ASTs differ, fallback mode logs `msg="Matchers input has disagreement"` and keeps using the classic result. The moment you enable `utf8-strict-mode`, that comparison disappears and Alertmanager silently switches to the UTF-8 interpretation.

| Behavior | `--enable-feature=classic-mode` | Default (fallback mode) | `--enable-feature=utf8-strict-mode` |
| :--- | :--- | :--- | :--- |
| Label name validation (`compat.IsValidLabelName`) | Legacy ASCII `[a-zA-Z_][a-zA-Z0-9_]*` | Any non-empty valid UTF-8 | Any non-empty valid UTF-8 |
| Dotted OTel labels (`service.name="api"`) | Rejected (`bad matcher format`) | Accepted cleanly | Accepted cleanly |
| Deprecated `match:` / `match_re:` with dotted labels | Rejected (`invalid label name`) | Rejected (`invalid label name`) | Rejected (`invalid label name`) |
| Unescaped regex backslash (`path=~"foo\.bar"`) | Accepted (spurious escape kept literal) | Accepted + `WARN` log + `suggestion` | Rejected (`invalid input`) |
| Empty unquoted value (`env=`) | Accepted | Accepted + `WARN` log (`suggestion="env=\"\""`) | Rejected (`expected label value`) |
| Go-valid escape in double quotes (`msg=~"foo\b.*"`) | Matches RE2 word boundary `\b` | Matches `\b` + `WARN: Matchers input has disagreement` | **Silently matches ASCII `0x08` backspace** (no warning, no error) |
| Config reload failure behavior | Keeps previous config; reload metric `0` | Only fails if invalid in *both* parsers | Rejects config with HTTP `500`; `alertmanager_config_last_reload_successful 0` |

## The Exact UTF-8 Grammar Rules and What Actually Breaks

Do not guess which characters need quotes in UTF-8 strict mode. The entire rule lives in three lines of [`matcher/parse/lexer.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/matcher/parse/lexer.go) (line 27):

```go
func isReserved(r rune) bool {
	return unicode.IsSpace(r) || strings.ContainsRune("{}!=~,\\\"'`", r)
}
```

And double-quoted tokens are decoded in [`matcher/parse/token.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/matcher/parse/token.go) (lines 81-83):

```go
func (t token) unquote() (string, error) {
	if t.kind == tokenQuoted {
		unquoted, err := strconv.Unquote(t.value)
```

Read those two functions together and every real-world migration failure makes immediate sense:

- **Exact reserved characters for unquoted tokens (both label names and values):** any Unicode whitespace plus `{`, `}`, `!`, `=`, `~`, `,`, `\`, `"`, `'`, and `` ` ``.
- **Not reserved in the matcher lexer:** `.`, `-`, `:`, `/`, `|`, `*`, `+`, `?`, `(`, `)`, `[`, `]`, `^`, `$`. That is why `service.name="payments"`, `env=~prod|staging`, `alertname=~High.*`, and `instance=10.0.0.1:9090` all parse without quotes in `utf8-strict-mode`. Still, you should always double-quote values and regexes defensively because adding a single quantifier `{1,3}`, escape `\.`, space, or `=` immediately breaks an unquoted token.
- **Double-quoted strings follow Go string literal rules (`strconv.Unquote`).** Unlike the classic OpenMetrics parser in `pkg/labels/parse.go` (which only unescapes `\n`, `\"`, and `\\` and leaves every other `\x` sequence untouched as a literal backslash), Go's `strconv.Unquote` **rejects** unknown escapes (`\.`, `\d`, `\s`, `\w`, `\+`) and **interprets** Go escapes (`\a`, `\b`, `\f`, `\r`, `\t`, `\v`, `\xNN`, `\uNNNN`, `\NNN`).

### Four Breakage Classes Verified Live Against Alertmanager `v0.35.1`

Every row below was tested directly against `quay.io/prometheus/alertmanager:v0.35.1` across `--enable-feature=classic-mode`, default fallback mode, and `--enable-feature=utf8-strict-mode`.

| Matcher string (after YAML parsing) | Classic mode | Default fallback mode | UTF-8 strict mode | Safe fix (valid in all modes unless noted) |
| :--- | :--- | :--- | :--- | :--- |
| `env=~prod\|staging` | Pass | Pass | Pass | `env=~"prod\|staging"` (defensive quoting) |
| `path=~foo\.bar` | Pass | Pass + `WARN` fallback | Fail: `9:10: \: invalid input` | `path=~"foo\\.bar"` |
| `path=~"foo\.bar"` | Pass | Pass + `WARN` fallback | Fail: `6:16: "foo\.bar": invalid input` | `path=~"foo\\.bar"` |
| `code=~"\d+"` | Pass | Pass + `WARN` fallback | Fail: `6:11: "\d+": invalid input` | `code=~"\\d+"` |
| `code=~[0-9]{3}` | Pass (**silently strips `}`!**) | Pass + `WARN` (**bad suggestion!**) | Fail: `11:12: unexpected {` | `code=~"[0-9]{3}"` |
| `env=` | Pass | Pass + `WARN` fallback | Fail: `end of input: expected label value` | `env=""` |
| `summary=disk full` | Pass | Pass + `WARN` fallback | Fail: `13:17: unexpected full` | `summary="disk full"` |
| `msg=failed!` | Pass | Pass + `WARN` fallback | Fail: `10:11: unexpected end of input` | `msg="failed!"` |
| `query=a=b` | Pass | Pass + `WARN` fallback | Fail: `7:8: unexpected =` | `query="a=b"` |
| `msg=~"foo\b.*"` | Pass (`\b` = word boundary) | Pass + `WARN` **disagreement** | **Pass (silently matches `0x08`!)** | `msg=~"foo\\b.*"` |
| `msg="foo\tbar"` | Pass (literal `\t`) | Pass + `WARN` **disagreement** | **Pass (matches TAB char!)** | `msg="foo\\tbar"` (literal) or literal tab |
| `service.name="payments"` | Fail (`bad matcher format`) | Pass | Pass | Valid in fallback and strict (UTF-8 only) |
| `"http.header=x"="1"` | Fail (`bad matcher format`) | Pass | Pass | Valid in fallback and strict (UTF-8 only) |

### Trap 1: The Silent Routing Break (`\b`, `\t`, `\xNN`, `\NNN`)

Look at what happens when a route matches word boundaries with `msg=~"foo\b.*"`. Using `amtool config routes test` on `quay.io/prometheus/alertmanager:v0.35.1` with an alert carrying `msg="foo bar"`:

```bash
# Default fallback mode: warns about disagreement, routes to oneuptime-pager
docker run --rm -v "$PWD:/cfg:ro" --entrypoint /bin/amtool \
  quay.io/prometheus/alertmanager:v0.35.1 \
  config routes test --config.file=/cfg/wordbound.yml 'msg="foo bar"'
```

```text
time=2026-12-04T19:55:09.062Z level=WARN source=parse.go:183 msg="Matchers input has disagreement" input="msg=~\"foo\\b.*\"" origin=config
oneuptime-pager
```

Now run the exact same command with `--enable-feature=utf8-strict-mode`:

```bash
# UTF-8 strict mode: exit code 0, zero warnings, silently drops to default receiver!
docker run --rm -v "$PWD:/cfg:ro" --entrypoint /bin/amtool \
  quay.io/prometheus/alertmanager:v0.35.1 \
  --enable-feature=utf8-strict-mode \
  config routes test --config.file=/cfg/wordbound.yml 'msg="foo bar"'
```

```text
time=2026-12-04T19:55:10.571Z level=WARN source=featurecontrol.go:174 msg="UTF-8 strict mode enabled"
default
```

In strict mode, `amtool --enable-feature=utf8-strict-mode check-config` also returns `SUCCESS` with exit code `0`. You will never know your alert stopped paging unless you check fallback mode logs for `Matchers input has disagreement` or test your routes. Fixing the matcher to `'msg=~"foo\\b.*"'` makes both parsers agree on the RE2 pattern `foo\b.*`.

### Trap 2: Do Not Blindly Copy Alertmanager's Fallback `suggestion` for Brace Quantifiers

Classic `pkg/labels/parse.go` (line 58) trims a trailing `}` unconditionally with `s = strings.TrimSuffix(s, "}")`, even when there was no opening `{` at the start of the matcher string. If your config has an unquoted regex quantifier like `code=~[0-9]{3}`:

1. In classic/fallback mode, `code=503` does **not** match `code=~[0-9]{3}`; it actually matched `code=5{3` because the trailing `}` was stripped before regex compilation.
2. Worse, Alertmanager's fallback log prints:
   ```text
   input="code=~[0-9]{3}" origin=config err="11:12: unexpected {: expected a comma or close brace" suggestion="code=~\"[0-9]{3\""
   ```
   Copying that `suggestion` verbatim preserves the missing `}` bug. Always double-quote regex quantifiers manually as `'code=~"[0-9]{3}"'`.

### Trap 3: Deprecated `match:` and `match_re:` Maps Reject Dotted Labels Even in Strict Mode

Even with `--enable-feature=utf8-strict-mode` enabled, deprecated map fields (`route.match`, `route.match_re`, `inhibit_rules[].source_match`, `source_match_re`, `target_match`, and `target_match_re`) still validate keys against `model.LabelNameRE` in [`config/config.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/config/config.go) (line 910), [`config/common/matchers.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/config/common/matchers.go) (line 38), and [`config/common/inhibitrule.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/config/common/inhibitrule.go) (lines 59 and 65):

```yaml
# Fails in BOTH default and utf8-strict-mode:
# FAILED: invalid label name "service.name"
route:
  routes:
    - receiver: oneuptime
      match:
        service.name: payments
```

Migrate those blocks to `matchers`, `source_matchers`, and `target_matchers`, which pass through `compat.Matchers` and accept UTF-8 label names (just like `group_by`, `equal`, and `route.labels`).

## Three-Layer Quoting: YAML vs Matcher Lexer vs RE2 Regex

The single biggest source of confusion during migration (and the reason Alertmanager `v0.33.0` added an explicit YAML-vs-matcher note in [the official configuration docs](https://prometheus.io/docs/alerting/latest/configuration/)) is that every matcher in `alertmanager.yml` passes through **three separate parsers in sequence**.

```mermaid
flowchart LR
    subgraph Pipeline["Three-Layer Parser Pipeline"]
        direction LR
        Y["Layer 1: YAML Parser (strips outer YAML quotes and escapes)"] --> M["Layer 2: Alertmanager Matcher Lexer (Go strconv.Unquote)"]
        M --> R["Layer 3: Go RE2 Regex Engine (regexp.Compile)"]
    end

    subgraph SingleQuoted["Single-Quoted YAML (Recommended)"]
        direction LR
        Y1["Single-quoted YAML: 2 backslashes before dot"] --> M1["Lexer receives 2 backslashes and unquotes to 1"]
        M1 --> R1["RE2 compiles literal dot (foo\.bar)"]
    end

    subgraph DoubleQuoted["Double-Quoted YAML (Avoid for Regexes)"]
        direction LR
        Y2["Double-quoted YAML: 4 backslashes before dot"] --> M2["YAML unescapes 4 to 2; Lexer unquotes 2 to 1"]
        M2 --> R2["RE2 compiles literal dot (foo\.bar)"]
    end
```

In plain YAML (no outer quotes), the inner double quotes around a matcher value belong to Alertmanager's lexer, **not** YAML. That causes two infamous YAML errors before Alertmanager's matcher parser even runs:

- **Leading double quote for a quoted label name:**
  ```yaml
  # YAML parse error: did not find expected '-' indicator
  matchers:
    - "service.name"="payments"
  ```
  YAML sees a leading `"` and expects the entire scalar to end at the closing `"`, so `="payments"` breaks YAML syntax. Wrap the whole item in single quotes (`- '"service.name"="payments"'`), or omit the inner quotes around `service.name` (`- 'service.name="payments"'`) because `.` is not a reserved character.
- **Colon-space inside an unquoted YAML item:**
  ```yaml
  # YAML parse error: cannot unmarshal !!map into string
  matchers:
    - msg=~"error: timeout"
  ```
  YAML interprets `error: timeout` as a mapping key/value because the string is not quoted at the YAML layer. Wrap the whole matcher in single quotes: `- 'msg=~"error: timeout"'`.

Use this table as your quick reference whenever you write or fix matchers in `alertmanager.yml`:

| Goal (RE2 or literal value) | Plain YAML (avoid for special chars) | Single-quoted YAML (recommended) | Double-quoted YAML (avoid for regexes) | YAML block scalar (best for complex quotes) |
| :--- | :--- | :--- | :--- | :--- |
| Literal dot regex `foo\.bar` | `path=~"foo\\.bar"` | `'path=~"foo\\.bar"'` | `"path=~\"foo\\\\.bar\""` | `\|-` followed by `path=~"foo\\.bar"` |
| Word boundary regex `foo\b.*` | `msg=~"foo\\b.*"` | `'msg=~"foo\\b.*"'` | `"msg=~\"foo\\\\b.*\""` | `\|-` followed by `msg=~"foo\\b.*"` |
| Regex with colon-space `err: \d+` | Broken YAML (`!!map`) | `'msg=~"err: \\d+"'` | `"msg=~\"err: \\\\d+\""` | `\|-` followed by `msg=~"err: \\d+"` |
| Dotted OTel label `service.name` | `service.name="api"` | `'service.name="api"'` | `"service.name=\"api\""` | `\|-` followed by `service.name="api"` |
| Label with reserved char `http.header=x` | Broken YAML (leading `"`) | `'"http.header=x"="1"'` | `"\"http.header=x\"=\"1\""` | `\|-` followed by `"http.header=x"="1"` |
| Value with single quote `don't-page` | `msg="don't-page"` | `'msg="don''t-page"'` (double `'`) | `"msg=\"don't-page\""` | `\|-` followed by `msg="don't-page"` |

## Why Plain `amtool check-config` Gives False Positives (And the Two-Pass Validator)

In [`cli/root.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/cli/root.go) (lines 52-64 and 159), `amtool` supports the exact same `--enable-feature` flag as the Alertmanager server, and defaults it to `""` (fallback mode).

That creates two complementary blind spots if you run only one command in CI:

1. **Running only `amtool check-config alertmanager.yml`:** prints `level=WARN` lines for broken matchers, then prints `SUCCESS` and exits **`0`**. CI stays green while production strict mode crashes.
2. **Running only `amtool --enable-feature=utf8-strict-mode check-config alertmanager.yml`:** exits `1` on the **first** broken matcher (hiding the remaining ones in the file), and exits **`0` with zero warnings** on silent semantic disagreements like `msg=~"foo\b.*"`.

The fix is a **two-pass validation pipeline** plus a static YAML check for deprecated `match`/`match_re` maps.

```mermaid
flowchart TD
    S["CI/CD Pull Request: alertmanager.yml"] --> P1["Pass 1: amtool check-config (default fallback mode)"]
    P1 --> P1A{"Any WARN for incompatible input?"}
    P1A -- "Yes" --> F1["Report ALL offending matchers in one run -> FAIL"]
    P1A -- "No" --> P1B{"Any WARN for Matchers input has disagreement?"}
    P1B -- "Yes" --> F2["Flag silent semantic changes (e.g. \b, \t, \xNN) -> FAIL"]
    P1B -- "No" --> P2["Pass 2: amtool --enable-feature=utf8-strict-mode check-config"]
    P2 --> P2A{"Exit code == 0?"}
    P2A -- "No" --> F3["Strict parser rejected config -> FAIL"]
    P2A -- "Yes" --> P3["Pass 3: YAML audit for deprecated match/match_re maps"]
    P3 --> P3A{"Deprecated maps found with --fail-on-deprecated?"}
    P3A -- "Yes" --> F4["Migrate match/match_re to matchers -> FAIL"]
    P3A -- "No" --> OK["PASS: Safe to deploy with --enable-feature=utf8-strict-mode"]
```

### Pre-Flight Validator Script (`validate_am_utf8.py`)

Save the script below in your alerting repository. It works either with a local `amtool` binary or with the pinned upstream container image (`--docker-image quay.io/prometheus/alertmanager:v0.35.1`) and has zero non-standard dependencies beyond optional `PyYAML` for the deprecated-map check.

```python
#!/usr/bin/env python3
r"""
Pre-flight validator for Alertmanager UTF-8 strict mode (--enable-feature=utf8-strict-mode).
Runs three checks against alertmanager.yml:
  1. Default fallback-mode pass: lists EVERY incompatible matcher AND catches silent
     parser disagreements (e.g. \b, \t, \xNN inside double quotes) in a single run.
  2. Strict-mode pass: enforces amtool --enable-feature=utf8-strict-mode check-config.
  3. Static YAML audit: flags deprecated match/match_re/source_match/target_match maps
     that reject UTF-8/dotted OpenTelemetry label names even in utf8-strict-mode.
"""
import argparse
import json
import os
import re
import shutil
import subprocess
import sys

try:
    import yaml
except ImportError:
    yaml = None

FALLBACK_WARN_RE = re.compile(r'msg="Alertmanager is moving to a new parser[^"]*"')
DISAGREE_WARN_RE = re.compile(r'msg="Matchers input has disagreement"')
SUGGESTION_RE = re.compile(r'suggestion="((?:\\.|[^"\\])*)"')
INPUT_RE = re.compile(r'input="((?:\\.|[^"\\])*)"')
ERR_RE = re.compile(r'err="((?:\\.|[^"\\])*)"')


def unquote_slog(match: re.Match | None) -> str:
    if not match:
        return "<unknown>"
    raw = match.group(1)
    try:
        return json.loads(f'"{raw}"')
    except json.JSONDecodeError:
        return raw


def run_amtool(
    config_path: str, extra_flags: list[str], docker_image: str | None
) -> tuple[int, str]:
    abs_path = os.path.abspath(config_path)
    if docker_image:
        docker_bin = shutil.which("docker")
        if not docker_bin:
            raise RuntimeError("docker not found on PATH")
        cfg_dir = os.path.dirname(abs_path)
        cfg_name = os.path.basename(abs_path)
        cmd = [
            docker_bin, "run", "--rm",
            "-v", f"{cfg_dir}:/etc/am-check:ro",
            "--entrypoint", "/bin/amtool",
            docker_image,
            *extra_flags,
            "check-config",
            f"/etc/am-check/{cfg_name}",
        ]
    else:
        amtool_bin = shutil.which("amtool")
        if not amtool_bin:
            raise RuntimeError(
                "amtool not found on PATH; pass --docker-image quay.io/prometheus/alertmanager:v0.35.1"
            )
        cmd = [amtool_bin, *extra_flags, "check-config", abs_path]

    proc = subprocess.run(cmd, capture_output=True, text=True)
    return proc.returncode, (proc.stdout + "\n" + proc.stderr).strip()


def audit_deprecated_maps(config_path: str) -> tuple[list[str], str | None]:
    findings: list[str] = []
    if yaml is None:
        return findings, "PyYAML is not installed; skipping deprecated match/match_re audit (install with: pip install pyyaml)"
    try:
        with open(config_path, "r", encoding="utf-8") as fh:
            doc = yaml.safe_load(fh)
    except (OSError, yaml.YAMLError) as exc:
        return findings, f"Could not parse YAML for deprecated-map audit: {exc}"
    if not isinstance(doc, dict):
        return findings, None

    def walk_route(node: dict, path: str) -> None:
        for old_key in ("match", "match_re"):
            if node.get(old_key):
                findings.append(
                    f"{path}.{old_key}: deprecated map syntax rejects UTF-8/dotted label names; migrate to {path}.matchers"
                )
        for idx, child in enumerate(node.get("routes") or []):
            if isinstance(child, dict):
                walk_route(child, f"{path}.routes[{idx}]")

    if isinstance(doc.get("route"), dict):
        walk_route(doc["route"], "route")

    for idx, rule in enumerate(doc.get("inhibit_rules") or []):
        if not isinstance(rule, dict):
            continue
        for old_key in (
            "source_match",
            "source_match_re",
            "target_match",
            "target_match_re",
        ):
            if rule.get(old_key):
                findings.append(
                    f"inhibit_rules[{idx}].{old_key}: deprecated map syntax rejects UTF-8/dotted label names; migrate to *_matchers"
                )
    return findings, None


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Validate Alertmanager matchers before enabling UTF-8 strict mode."
    )
    parser.add_argument("config", help="Path to alertmanager.yml")
    parser.add_argument(
        "--docker-image",
        default=None,
        help="Run amtool inside this Alertmanager container image",
    )
    parser.add_argument(
        "--fail-on-deprecated",
        action="store_true",
        help="Fail if deprecated match/match_re maps exist",
    )
    args = parser.parse_args()

    if not os.path.isfile(args.config):
        print(f"[FAIL] Config file not found: {args.config}")
        return 1

    errors = 0

    try:
        # Pass 1: Default fallback mode (surfaces all incompatibilities + silent disagreements)
        fb_rc, fb_out = run_amtool(args.config, [], args.docker_image)
        # Pass 2: UTF-8 strict mode (hard enforcement)
        strict_rc, strict_out = run_amtool(
            args.config, ["--enable-feature=utf8-strict-mode"], args.docker_image
        )
    except RuntimeError as exc:
        print(f"[FAIL] {exc}")
        return 1

    fallback_lines = [
        line for line in fb_out.splitlines() if FALLBACK_WARN_RE.search(line)
    ]
    disagree_lines = [
        line for line in fb_out.splitlines() if DISAGREE_WARN_RE.search(line)
    ]

    if fb_rc != 0:
        print(f"[FAIL] Baseline check-config failed (exit {fb_rc}):\n{fb_out}")
        errors += 1

    for line in fallback_lines:
        inp = INPUT_RE.search(line)
        err = ERR_RE.search(line)
        sug = SUGGESTION_RE.search(line)
        print(
            "[FAIL] Incompatible with UTF-8 strict mode:\n"
            f"       input:      {unquote_slog(inp)}\n"
            f"       error:      {unquote_slog(err)}\n"
            f"       suggestion: {unquote_slog(sug) if sug else '<none>'}  (verify manually if regex uses braces {{}}!)"
        )
        errors += 1

    for line in disagree_lines:
        inp = INPUT_RE.search(line)
        print(
            "[FAIL] Silent semantic disagreement between classic and UTF-8 parsers:\n"
            f"       input: {unquote_slog(inp)}\n"
            "       hint:  escape backslashes inside double quotes (e.g. \\\\b instead of \\b, \\\\t instead of \\t)"
        )
        errors += 1

    if strict_rc != 0:
        print(
            f"[FAIL] amtool --enable-feature=utf8-strict-mode check-config failed (exit {strict_rc}):"
        )
        for line in strict_out.splitlines():
            stripped = line.strip()
            if not stripped or 'msg="UTF-8 strict mode enabled"' in stripped:
                continue
            print(f"       {stripped}")
        errors += 1

    # Pass 3: Static YAML audit for deprecated match/match_re maps
    deprecated_items, audit_err = audit_deprecated_maps(args.config)
    if audit_err:
        if args.fail_on_deprecated and yaml is None:
            print(f"[FAIL] {audit_err}")
            errors += 1
        else:
            print(f"[WARN] {audit_err}")
    for item in deprecated_items:
        prefix = "[FAIL]" if args.fail_on_deprecated else "[WARN]"
        print(f"{prefix} {item}")
        if args.fail_on_deprecated:
            errors += 1

    if errors == 0:
        print(
            f"[PASS] {args.config} is clean for --enable-feature=utf8-strict-mode (0 errors, 0 parser disagreements)."
        )
        return 0

    print(
        f"\nValidation failed with {errors} issue(s). Fix before enabling --enable-feature=utf8-strict-mode."
    )
    return 1


if __name__ == "__main__":
    sys.exit(main())
```

Running it against a config containing all four breakage classes surfaces every single issue in one pass:

```bash
python3 scripts/validate_am_utf8.py alertmanager.yml \
  --docker-image quay.io/prometheus/alertmanager:v0.35.1
```

```text
[FAIL] Incompatible with UTF-8 strict mode:
       input:      path=~"foo\.bar"
       error:      6:16: "foo\.bar": invalid input
       suggestion: path=~"foo\\.bar"  (verify manually if regex uses braces {}!)
[FAIL] Incompatible with UTF-8 strict mode:
       input:      code=~[0-9]{3}
       error:      11:12: unexpected {: expected a comma or close brace
       suggestion: code=~"[0-9]{3"  (verify manually if regex uses braces {}!)
[FAIL] Incompatible with UTF-8 strict mode:
       input:      env=
       error:      end of input: expected label value
       suggestion: env=""  (verify manually if regex uses braces {}!)
[FAIL] Silent semantic disagreement between classic and UTF-8 parsers:
       input: msg=~"foo\b.*"
       hint:  escape backslashes inside double quotes (e.g. \\b instead of \b, \\t instead of \t)
[FAIL] amtool --enable-feature=utf8-strict-mode check-config failed (exit 1):
       Checking '/etc/am-check/alertmanager.yml'  FAILED: 6:16: "foo\.bar": invalid input
       amtool: error: failed to validate 1 file(s)
[WARN] route.routes[1].match: deprecated map syntax rejects UTF-8/dotted label names; migrate to route.routes[1].matchers

Validation failed with 5 issue(s). Fix before enabling --enable-feature=utf8-strict-mode.
```

Wire the script into CI (for example, GitHub Actions) so nobody re-introduces an unescaped regex after you finish migrating:

```yaml
name: Validate Alertmanager UTF-8 Strict Mode
on:
  pull_request:
    paths:
      - "alertmanager/**"

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run two-pass Alertmanager UTF-8 matcher validator
        run: |
          python3 -c "import yaml" 2>/dev/null || pip install --quiet pyyaml
          python3 scripts/validate_am_utf8.py alertmanager/alertmanager.yml \
            --docker-image quay.io/prometheus/alertmanager:v0.35.1 \
            --fail-on-deprecated
```

## What Lives Outside `alertmanager.yml`: API Filters, Prometheus Operator, and the Web UI

Validating `alertmanager.yml` alone is not enough. Three other surfaces parse or generate matchers and can break when you flip `--enable-feature=utf8-strict-mode`.

### 1. HTTP `/api/v2` Query Filters and `amtool` Scripts

In [`api/v2/api.go`](https://github.com/prometheus/alertmanager/blob/v0.35.1/api/v2/api.go) (lines 890-901), Alertmanager parses `filter` and `receiver_matchers` query parameters through `compat.Matcher(matcherString, "api")` on four endpoints:

- `GET /api/v2/alerts?filter=...&receiver_matchers=...`
- `GET /api/v2/alerts/groups?filter=...&receiver_matchers=...`
- `GET /api/v2/silences?filter=...`
- `GET /api/v2/receivers?receiver_matchers=...`

Here is the live behavior difference verified on `quay.io/prometheus/alertmanager:v0.35.1`:

```bash
# Default fallback mode: returns HTTP 200 and logs a WARN with origin=api
curl -i -G "http://localhost:9093/api/v2/alerts" \
  --data-urlencode 'filter=path=~"foo\.bar"'
# HTTP/1.1 200 OK -> []

# UTF-8 strict mode: rejects the exact same query with HTTP 400!
curl -i -G "http://localhost:9093/api/v2/alerts" \
  --data-urlencode 'filter=path=~"foo\.bar"'
# HTTP/1.1 400 Bad Request -> "6:16: \"foo\\.bar\": invalid input"

# Fixed query (works in both fallback and strict mode):
curl -i -G "http://localhost:9093/api/v2/alerts" \
  --data-urlencode 'filter=path=~"foo\\.bar"'
# HTTP/1.1 200 OK -> []
```

Notice a subtle distinction for **creating silences** via `POST /api/v2/silences`: the JSON body sends structured matcher objects (`{"name": "service.name", "value": "foo\\.bar", "isRegex": true, "isEqual": true}`), which bypass the text matcher lexer completely. JSON unescaping turns `"foo\\.bar"` into the RE2 pattern `foo\.bar`, and `name` is validated by `compat.IsValidLabelName`. By contrast, `amtool silence add` and `amtool alert query` pass CLI arguments through `compat.Matcher(..., "cli")`, so shell scripts invoking `amtool` must also quote and escape matchers properly.

Before enabling `utf8-strict-mode` in production, query your existing Alertmanager logs over a full 7-day window (while still running in default fallback mode) to find every external script or dashboard sending legacy `filter=` parameters:

```bash
# Inspect Alertmanager pod logs for config, API, or CLI fallback warnings
kubectl -n monitoring logs -l app.kubernetes.io/name=alertmanager --since=168h \
  | grep -E 'Alertmanager is moving to a new parser|Matchers input has disagreement'
```

Every `origin=api` line reveals a live HTTP client you need to fix before turning on strict mode.

### 2. Prometheus Operator `v0.95.2`: `enableFeatures` and `AlertmanagerConfig` CRDs

In Prometheus Operator `v0.95.2`, `Alertmanager.spec.enableFeatures` passes `--enable-feature` directly to the Alertmanager container for Alertmanager `>= v0.27.0` ([`pkg/alertmanager/statefulset.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/alertmanager/statefulset.go), lines 309-314):

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Alertmanager
metadata:
  name: main
  namespace: monitoring
spec:
  version: v0.35.1
  enableFeatures:
    - utf8-strict-mode
```

How `AlertmanagerConfig` CRDs behave under `utf8-strict-mode` depends on where the matcher comes from:

- **Structured `AlertmanagerConfig` matchers (`v1alpha1` and `v1beta1`)** serialize through `Matcher.String()` in [`pkg/apis/monitoring/v1alpha1/alertmanager_config_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1alpha1/alertmanager_config_types.go) (lines 1450 and 1511; identical helper in [`v1beta1/alertmanager_config_types.go`](https://github.com/prometheus-operator/prometheus-operator/blob/v0.95.2/pkg/apis/monitoring/v1beta1/alertmanager_config_types.go), lines 1407 and 1480):
  ```go
  func (in Matcher) String() string {
      return fmt.Sprintf(`%s%s"%s"`, in.Name, in.MatchType, openMetricsEscape(in.Value))
  }
  ```
  Because `openMetricsEscape` automatically doubles backslashes (`\` -> `\\`), escapes `"` and `\n`, and wraps `in.Value` in double quotes, regex values like `value: 'foo\.bar'` inside an `AlertmanagerConfig` CRD render safely as `path=~"foo\\.bar"`.
- **Two caveats remain in Kubernetes:**
  1. `Matcher.String()` does **not** double-quote `in.Name`. Dotted OpenTelemetry names like `service.name` work cleanly because `.` is unreserved, but any label name containing a reserved character (space, `=`, `,`, `'`, `"`, `{`, `}`, `\`) will fail to parse unless you upgrade or avoid reserved characters in `name`.
  2. Your base `spec.configSecret` (`alertmanager.yaml`) is **not** rewritten by `Matcher.String()`. Extract the rendered secret (`alertmanager-<name>-generated`) from a staging cluster and run `validate_am_utf8.py` against the final merged configuration before flipping `enableFeatures: ["utf8-strict-mode"]`.

### 3. Alertmanager Web UI and Dotted OpenTelemetry Labels (Issue #5042)

Even when the Alertmanager backend accepted dotted OpenTelemetry labels (`host.name`, `host.type`, `service.name`, `service.namespace`) under `--enable-feature=utf8-strict-mode`, Alertmanager `v0.31.1` and earlier suffered from [prometheus/alertmanager#5042](https://github.com/prometheus/alertmanager/issues/5042):

- Clicking **Silence** on an alert carrying dotted labels produced an **empty** matcher form because the Elm UI parser rejected `.` in label names and silently discarded the entire filter expression.
- Typing `host.name="server-01"` manually left the `+` button disabled.
- Previewing affected alerts on an existing silence with dotted labels dropped the filter and displayed **all** alerts.

This was fixed in [PR #5089](https://github.com/prometheus/alertmanager/pull/5089), shipped in **Alertmanager `v0.32.0`**, which updated `isReservedChar` and `syntaxChars` in `ui/app/src/Utils/Filter.elm` (lines 366 and 396) to match the Go backend's exact reserved character set. Always upgrade to **`>= v0.32.0`** (ideally `v0.35.1`) before rolling out `utf8-strict-mode` with OpenTelemetry labels.

### Pre-Migration Checklist

| Surface | What to check before enabling `utf8-strict-mode` | How to verify |
| :--- | :--- | :--- |
| `alertmanager.yml` (`route.matchers`, `inhibit_rules`) | Zero fallback warnings, zero silent disagreements, zero strict errors | `python3 validate_am_utf8.py alertmanager.yml --fail-on-deprecated` |
| Legacy `match:` / `match_re:` maps | Migrated to `matchers:` / `source_matchers:` / `target_matchers:` | `--fail-on-deprecated` flag in validator script |
| Prometheus Operator generated config | Final merged `alertmanager-<name>-generated` secret passes both passes | Extract secret in staging and run `validate_am_utf8.py` |
| HTTP `/api/v2` `?filter=` and `?receiver_matchers=` | Zero `origin=api` warnings in production logs over 7 days | `grep -E 'moving to a new parser\|disagreement'` on Alertmanager logs |
| `amtool` cron jobs and runbooks | Zero `origin=cli` warnings; quote values and escape `\` in regexes | Test scripts with `amtool --enable-feature=utf8-strict-mode ...` |
| Alertmanager Web UI | Running Alertmanager `>= v0.32.0` (fix for Issue #5042 / PR #5089) | Click Silence on an alert with `service.name` and verify pre-populated matchers |

## Troubleshooting Rollout Failures and Safe Rollout Steps

If something breaks during rollout, trace the failure mode directly:

```mermaid
flowchart TD
    T["Symptom after enabling utf8-strict-mode"] --> Q1{"Alertmanager fails startup or /-/reload returns HTTP 500?"}
    Q1 -- "Yes" --> A1["Read err column offset in logs; run validate_am_utf8.py to list every unescaped backslash, empty env=, or unquoted reserved char"]
    Q1 -- "No" --> Q2{"Alerts route to wrong receiver or drop to default?"}
    Q2 -- "Yes" --> A2["Run default fallback mode check-config and search for 'Matchers input has disagreement' (look for \b, \t, \xNN in double quotes); verify with amtool config routes test"]
    Q2 -- "No" --> Q3{"Dashboards or scripts get HTTP 400 on /api/v2/?"}
    Q3 -- "Yes" --> A3["Inspect ?filter= and ?receiver_matchers= params; double-quote values and double backslashes (or temporarily drop utf8-strict-mode flag to log origin=api callers)"]
    Q3 -- "No" --> Q4{"Web UI Silence form empty on dotted OTel labels?"}
    Q4 -- "Yes" --> A4["Check alertmanager --version; upgrade to >= v0.32.0 (Issue #5042 / PR #5089)"]
    Q4 -- "No" --> A5["Check alertmanager_config_last_reload_successful and receiver delivery logs"]
```

Follow this rollout sequence for zero dropped pages:

1. **Upgrade to Alertmanager `v0.35.1` (still in default fallback mode).** Upgrading first gives you the Web UI UTF-8 fix from `v0.32.0` and keeps fallback safety active while you audit logs.
2. **Audit 7 days of Alertmanager logs** for `origin=config`, `origin=api`, and `origin=cli` warnings.
3. **Run `validate_am_utf8.py` in CI** on every `alertmanager.yml` (and rendered Prometheus Operator secret) until it exits `0` with zero fallback warnings and zero parser disagreements.
4. **Verify routing equivalence** for regex routes using `amtool --enable-feature=utf8-strict-mode config routes test --config.file=alertmanager.yml ...`.
5. **Enable `--enable-feature=utf8-strict-mode`** in staging, then production, while alerting on `alertmanager_config_last_reload_successful == 0` and `4xx` spikes on `/api/v2/`.
6. **Know the safe rollback flag:** if you must roll back after adding dotted OpenTelemetry labels to `alertmanager.yml`, remove `--enable-feature=utf8-strict-mode` to return to **default fallback mode** (do **not** roll back to `--enable-feature=classic-mode`, because classic mode rejects dotted label names like `service.name`).

## Keeping OpenTelemetry Alert Routing Reliable in OneUptime

When your stack sends Prometheus 3.x alerts carrying OpenTelemetry resource attributes (`service.name`, `deployment.environment.name`, `k8s.cluster.name`) through Alertmanager to [OneUptime's Prometheus Alertmanager integration](https://oneuptime.com/docs/en/integrations/prometheus-alertmanager) alongside [OneUptime OpenTelemetry telemetry](https://oneuptime.com/docs/telemetry/open-telemetry), matcher quoting bugs have an immediate blast radius: a failed `/-/reload` freezes routing updates, and a silent `\b` disagreement diverts production pages away from your OneUptime Incoming Request webhook receiver into a low-priority default receiver.

Running the two-pass validator on every pull request guarantees that your Alertmanager config stays strictly valid as you adopt dotted OpenTelemetry labels, while pairing cleanly with [scheduling recurring Alertmanager maintenance windows in a local time zone](https://oneuptime.com/blog/post/2026-12-04-schedule-recurring-alertmanager-maintenance-windows-local-timezone/view), [alerting separately on Blackbox scrape vs target probe failures](https://oneuptime.com/blog/post/2026-12-04-alert-separately-blackbox-scrape-vs-target-probe-failures/view), and [diagnosing missing `service.name` retry loops in OTel metric routing](https://oneuptime.com/blog/post/2026-12-04-diagnose-missing-service-name-otel-metric-routing-retry-loops/view).
