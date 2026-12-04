# How to Fail Synthetic GraphQL Checks on Resolver Errors Returned with HTTP 200

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Synthetic Monitoring, GraphQL, Playwright, API Monitoring, Observability

Description: Detect GraphQL HTTP 200 resolver failures in Playwright, curl+jq, and OneUptime synthetic monitors using structural JSON validation, error classification, and browser interception.

Your primary database connection pool is exhausted. Every GraphQL resolver that touches customer or catalog data throws an unhandled exception, and your API returns this payload to every client:

```json
{
  "errors": [
    {
      "message": "Database connection pool exhausted",
      "locations": [{ "line": 2, "column": 3 }],
      "path": ["viewer"],
      "extensions": { "code": "INTERNAL_SERVER_ERROR" }
    }
  ],
  "data": null
}
```

The HTTP status code on that response is `200 OK`.

Every HTTP-status uptime probe, load balancer check, and `curl -f` smoke test stays green. Your status page reads 100% Operational while customers stare at empty screens and spinning loaders.

This happens by design in GraphQL. Unlike REST APIs where `500` or `503` signals a backend failure at the HTTP layer, GraphQL models field resolution failures inside the JSON response body while returning `200 OK` at the transport layer. Fixing this requires synthetic monitors that validate HTTP status, `Content-Type`, JSON structure, `errors[]`, required `data` fields, and domain union error types together.

> Behavior and code in this guide were verified against the **GraphQL Specification (September 2026 / September 2025)**, the **GraphQL-over-HTTP Specification (September 2026 Edition)**, **Playwright v1.65.2**, and **OneUptime 18.3.0** source code, and live-tested locally against a mock GraphQL server across healthy, error, and adversarial response scenarios using Node.js v26.13.1, `curl 8.5.0`, and `jq 1.7`.

## Why GraphQL Resolver Errors Return HTTP 200

Standard HTTP availability probes assume transport status equals application health. That assumption breaks on GraphQL endpoints because of how the GraphQL execution model separates request failures from resolver execution failures.

```mermaid
flowchart LR
    G["GraphQL Gateway returns HTTP 200 with errors array or HTML login page"] --> S["Status-Code-Only Monitor (curl -f or HTTP 2xx check)"]
    G --> J["JSON-Aware GraphQL Synthetic Check"]
    S --> S1["Checks status == 200 only"]
    S1 --> S2["FALSE GREEN: Status page stays Operational during outage"]
    J --> J1["Checks status == 200 and GraphQL JSON Content-Type"]
    J1 --> J2["Parses JSON and validates errors array and required data paths"]
    J2 --> J3["ACCURATE FAIL: Pages on-call with operationName, path, code, request ID"]
```

### What the GraphQL Specification Requires

Section 7 (*Response*) of the [GraphQL Specification (September 2026)](https://spec.graphql.org/September2026/) (building on the September 2025 and October 2021 editions) defines two distinct response maps for queries and mutations:

1. **Request Error Result:** Returned when an error happens *before* execution begins (malformed syntax, schema validation failure, ambiguous operation name, or variable coercion failure). The response map **must** contain a non-empty `"errors"` list and **must not** contain a `"data"` entry.
2. **Execution Result:** Returned whenever the operation actually executes. The response map **must** contain `"data"` (an object with resolved fields, or `null` if an execution error bubbled through a `Non-Null` root field). If any resolver raises an **execution error** (called a *field error* in pre-2026 editions of the spec), the response **must** also include a non-empty `"errors"` list with `"message"`, optional `"locations"`, `"path"` (the exact response path segments including aliases and 0-indexed list positions), and optional `"extensions"`.
3. **No Empty `"errors"` Array When Healthy:** The specification explicitly states that if a request completes without raising errors, the `"errors"` entry **must not be present**. In practice, some older or custom GraphQL gateways violate this rule and emit `"errors": []`. A production synthetic check must treat `"errors": []` as healthy (no errors), while still failing on a non-empty `"errors"` array or a malformed non-array `"errors"` value.

### Why `application/graphql-response+json` Does Not Eliminate HTTP 200 Errors

The [GraphQL-over-HTTP Specification (September 2026 Edition)](https://http-spec.graphql.org/September2026/) defines the `application/graphql-response+json` media type so compliant servers can distinguish GraphQL payloads from proxy or gateway errors and use standard HTTP `4xx`/`5xx` status codes for **request errors** (`400 Bad Request` for unparseable JSON or GraphQL syntax, `422 Unprocessable Content` for validation or variable coercion errors, `405 Method Not Allowed` for mutations sent over `GET`).

However, when the operation *executes* and a resolver throws an error:

- If `"data"` is present and non-null (partial response), the GraphQL-over-HTTP specification **requires** (`MUST`) a `2xx` status code.
- Legacy `application/json` servers and almost all current production GraphQL servers (Apollo Server, GraphQL Yoga, HotChocolate, Strawberry, `gqlgen`, AWS AppSync, Hasura) return **`200 OK`** for both partial responses and `data: null` execution failures.
- The GraphQL-over-HTTP September 2026 Edition recommends (`SHOULD`) a custom (non-IANA) `294 Partial Success` status code when both `"data"` (even if `null`) and `"errors"` are present under `application/graphql-response+json`, which IETF RFC 9110 still requires unrecognized HTTP clients to treat as equivalent to `200 OK`.

Even if you send `Accept: application/graphql-response+json, application/json;q=0.9` to a modern server, **resolver outages will still arrive with a `2xx` status code**. Relying on HTTP status alone is never sufficient.

### The 6 Real-World GraphQL Failure Modes

A synthetic GraphQL monitor must handle all six of these response shapes cleanly:

| Failure Mode | Typical HTTP Status | Typical `Content-Type` | Payload Shape | Should Check Fail? |
| --- | --- | --- | --- | --- |
| 1. Transport or Gateway Outage | `502`, `503`, `504`, timeout | `text/html`, `text/plain`, or none | Gateway error page or connection reset | Yes (critical transport failure) |
| 2. GraphQL Request Error (syntax, validation, persisted query) | `400` or `422` (`graphql-response+json`), or `200` (legacy `application/json`) | `application/graphql-response+json` or `application/json` | `errors: [...]`, **no `data` key** | Yes (query drift, schema breaking change, or gateway config error) |
| 3. Full Resolver Failure | `200` (or `294` under `graphql-response+json`) | `application/graphql-response+json` or `application/json` | `data: null` (or root field `null`) + non-empty `errors: [...]` | Yes (critical backend outage) |
| 4. Partial Data Failure | `200` (or `294` under `graphql-response+json`) | `application/graphql-response+json` or `application/json` | Partial `data: {...}` + non-empty `errors: [...]` | Depends on policy (fail on critical paths; optionally warn on non-critical widgets) |
| 5. Domain "Errors as Data" | `200` | `application/graphql-response+json` or `application/json` | `data: { result: { __typename: "RateLimitedError" } }` or `userErrors: [...]`, **`errors` absent** | Yes when critical probe path hits unexpected domain failure |
| 6. Proxy, WAF, or SSO Login Interception | `200` | `text/html; charset=utf-8` | `<!doctype html><html>...Sign in...</html>` | Yes (non-GraphQL `Content-Type` on HTTP 200) |

## Why Naive Substring Rules Backfire

When teams first get burned by an HTTP 200 GraphQL outage, the quickest reflex is adding a text filter like `Response Body does not contain "errors"` to their existing HTTP monitor. That shortcut breaks in both directions: it pages on healthy traffic and stays silent during real outages.

| Scenario | Response Payload Snippet | Naive Rule: `body does not contain "errors"` | Structural JSON Validation |
| --- | --- | --- | --- |
| Non-compliant healthy server | `{"data":{"viewer":{"id":"1"}},"errors":[]}` | **False FAIL** (matches `"errors"`) | **PASS** (`errors` is empty array, `data` valid) |
| Legitimate field or text mentioning errors | `{"data":{"catalog":{"statusNote":"0 errors detected"}}}` | **False FAIL** (matches `errors` inside string value) | **PASS** (no top-level `errors` key) |
| WAF or SSO redirect returning HTTP 200 HTML | `<html><body><h1>Sign in</h1></body></html>` | **False PASS** (word `"errors"` does not appear in HTML) | **FAIL** (non-JSON `Content-Type` and missing `data`) |
| Empty or truncated HTTP 200 body | `` or `{}` | **False PASS** (no `"errors"` substring) | **FAIL** (`data` missing or null) |
| Domain union error ("errors as data") | `{"data":{"checkoutPreview":{"__typename":"RateLimitedError"}}}` | **False PASS** (no top-level `"errors"` key) | **FAIL** (domain `__typename` assertion catches it) |
| Malformed non-array `errors` property | `{"data":{"viewer":{"id":"1"}},"errors":"timeout"}` | FAIL (accidentally) | **FAIL** (explicit malformed schema diagnostic) |

Structural validation parses the JSON document and inspects the exact top-level `errors` and `data` keys, never raw substrings.

## Designing a GraphQL Validation and Alert Routing Policy

Before writing scripts or monitor criteria, decide how your check should classify every possible response. Here is the validation pipeline that every pattern in this post implements:

```mermaid
flowchart TD
    A["Send GraphQL POST with Accept: application/graphql-response+json, application/json;q=0.9"] --> B{"HTTP status == 200 (or 294 if partial policy enabled)?"}
    B -->|"No (4xx, 5xx, or disallowed 294)"| F1["FAIL: Log HTTP status, request ID, and parsed GraphQL errors if JSON"]
    B -->|"Yes"| C{"Content-Type is application/graphql-response+json or application/json?"}
    C -->|"No (e.g. text/html WAF/SSO page)"| F2["FAIL: Non-GraphQL Content-Type on HTTP 200"]
    C -->|"Yes"| D{"Valid JSON object?"}
    D -->|"No"| F3["FAIL: Truncated or malformed JSON body"]
    D -->|"Yes"| E{"Top-level errors key present?"}
    E -->|"Present and non-array"| F4["FAIL: Malformed non-array errors field"]
    E -->|"Present and length > 0"| G{"All errors match allowed non-critical paths and codes?"}
    G -->|"No"| F5["FAIL: Critical resolver error(s) with code, path, message, request ID"]
    G -->|"Yes"| H["Record degraded warning metric/annotation"]
    E -->|"Absent or empty array []"| I{"data is non-null object and required paths exist?"}
    H --> I
    I -->|"No"| F6["FAIL: Missing or null critical data field"]
    I -->|"Yes"| J{"Domain union __typename / userErrors check passes?"}
    J -->|"No"| F7["FAIL: Domain error returned as data"]
    J -->|"Yes"| P["PASS: GraphQL check healthy"]
```

### Routing Errors by `extensions.code` and `path`

Not every GraphQL error implies the same operational response. Most GraphQL servers populate `extensions.code` (for example, Apollo Server's built-in `ApolloServerErrorCode` values like `INTERNAL_SERVER_ERROR`, `GRAPHQL_VALIDATION_FAILED`, and `PERSISTED_QUERY_NOT_FOUND`, alongside application codes like `UNAUTHENTICATED` or `DOWNSTREAM_TIMEOUT`).

| `extensions.code` (or Condition) | Likely Root Cause | Synthetic Check Result | Alert Routing |
| --- | --- | --- | --- |
| `INTERNAL_SERVER_ERROR` or unspecified code with `path` | Unhandled resolver exception, DB outage, downstream crash | **FAIL (Critical)** | Page primary service on-call |
| `DOWNSTREAM_TIMEOUT`, `SERVICE_UNAVAILABLE`, `BAD_GATEWAY` | Subgraph or upstream dependency timeout | **FAIL (Critical)** on core path; **Degraded** on optional path | Page on-call if core path; warn Slack/ticket if optional widget |
| `GRAPHQL_PARSE_FAILED`, `GRAPHQL_VALIDATION_FAILED`, `OPERATION_RESOLUTION_FAILURE` | Schema breaking change deployed or synthetic query syntax broken | **FAIL (Critical)** | Alert API deployment pipeline / schema owners immediately |
| `PERSISTED_QUERY_NOT_FOUND` | APQ cache flushed (e.g., Redis restart) and client did not retry with full query | **FAIL (Critical)** | Page platform/gateway team; verify APQ fallback path |
| `UNAUTHENTICATED`, `FORBIDDEN` | Synthetic probe token expired, revoked, or RBAC misconfigured | **FAIL (High)** | Alert monitor owners / auth team (check token rotation) |
| `BAD_USER_INPUT` | Synthetic query variables stale (e.g., deleted fixture ID) | **FAIL (Warning/High)** | Alert test/SRE maintainers to refresh synthetic fixture |
| Domain `__typename: "*Error"` or non-empty `userErrors` | Rate limiting, feature-flag kill switch, or broken business invariant | **FAIL (Critical)** | Page owning product/API team |

Keep your synthetic availability check tightly aligned with how you calculate service availability. If you also track probe retries and load-balancer checks in your SLO math, see [How to Count Retries, Synthetic Checks, and Load Balancer Results in an Availability SLI](https://oneuptime.com/blog/post/2026-08-29-how-to-count-retries-synthetic-checks-and-load-balancer-results-in-an-availability-sli/view).

## Pattern 1: Hardened `curl` + `jq` Probe for CI and Container Checks

If you run GraphQL checks from CI pipelines, Kubernetes CronJobs, or shell-based blackbox probes, `curl -f` (`--fail`) gives a false sense of security. Running `curl -sf` against a GraphQL endpoint returning a full resolver outage exits with status `0`:

```bash
$ curl -sf -X POST -H 'Content-Type: application/json' \
  -d '{"query":"{ viewer { id } }"}' \
  "http://127.0.0.1:18089/graphql?scenario=root-null-error"
{"errors":[{"message":"Database connection pool exhausted","locations":[{"line":2,"column":3}],"path":["viewer"],"extensions":{"code":"INTERNAL_SERVER_ERROR"}}],"data":null}
$ echo "exit code: $?"
exit code: 0
```

Two other pitfalls frequently bite shell scripts: building GraphQL JSON payloads with fragile Bash quote concatenation (which breaks on nested quotes or `$variables`), and failing to inspect `Content-Type` before piping HTML into `jq`.

This hardened script uses `jq -nc` to construct a valid JSON request body, captures headers and body separately, validates HTTP status, `Content-Type`, JSON structure, `errors`, and required `data` paths, and extracts GraphQL error details even on `400`/`422`/`294` responses:

```bash
#!/usr/bin/env bash
set -euo pipefail

ENDPOINT="${1:?Usage: graphql-probe.sh <endpoint>}"
OPERATION_NAME="${OPERATION_NAME:-SyntheticHealthCheck}"
QUERY='query SyntheticHealthCheck { viewer { id plan } catalog { itemCount } }'
VARIABLES_JSON="${VARIABLES_JSON:-{}}"

# Build valid JSON without brittle shell quote escaping
payload="$(jq -nc \
  --arg query "$QUERY" \
  --arg op "$OPERATION_NAME" \
  --argjson vars "$VARIABLES_JSON" \
  '{query: $query, operationName: $op, variables: $vars}')"

hdr_file="$(mktemp)"
body_file="$(mktemp)"
trap 'rm -f "$hdr_file" "$body_file"' EXIT

curl_args=(
  --silent
  --show-error
  --max-time 10
  --request POST
  --header "Content-Type: application/json"
  --header "Accept: application/graphql-response+json, application/json;q=0.9"
  --dump-header "$hdr_file"
  --output "$body_file"
  --write-out "%{http_code}"
  --data "$payload"
)

# Pass auth via env var; never print this token in diagnostics
if [[ -n "${GRAPHQL_BEARER_TOKEN:-}" ]]; then
  curl_args+=(--header "Authorization: Bearer ${GRAPHQL_BEARER_TOKEN}")
fi

http_status="$(curl "${curl_args[@]}" "$ENDPOINT")"

extract_header() {
  local target="$1"
  awk -v target="$target" '
    {
      line = $0
      sub(/\r$/, "", line)
      idx = index(line, ":")
      if (idx > 0 && tolower(substr(line, 1, idx - 1)) == target) {
        val = substr(line, idx + 1)
        sub(/^[[:space:]]+/, "", val)
        sub(/[[:space:]]+$/, "", val)
        found = val
      }
    }
    END { print found }
  ' "$hdr_file"
}

content_type="$(extract_header "content-type")"
content_type_lc="$(printf '%s' "$content_type" | tr '[:upper:]' '[:lower:]')"
request_id="$(extract_header "x-request-id")"

summarize_gql_errors() {
  jq -r '
    if (type == "object") and (.errors | type == "array") and (.errors | length > 0) then
      .errors
      | map(
          if type == "object" then
            "\((if (.extensions | type == "object") and (.extensions.code | type == "string") and (.extensions.code != "") then .extensions.code else "UNSPECIFIED" end)) @ \((if (.path | type == "array") and (.path | length > 0) then (.path | map(tostring) | join(".")) else "(root)" end)): \((if (.message | type == "string") and (.message != "") then .message else "no message" end))"
          else
            "MALFORMED_ERROR_ITEM @ (root): \(tostring)"
          end
        )
      | join(" | ")
    elif (type == "object") and has("errors") and (.errors | type != "array") then
      "malformed non-array errors field"
    else
      ""
    end
  ' "$body_file" 2>/dev/null || true
}

if [[ "$http_status" != "200" ]]; then
  detail="$(summarize_gql_errors)"
  echo "FAIL: HTTP ${http_status} on ${OPERATION_NAME} (request_id=${request_id:-none}, content_type=${content_type:-none})${detail:+: $detail}" >&2
  exit 1
fi

if [[ ! "$content_type_lc" =~ ^application/(graphql-response\+json|json)([[:space:]]*;|$) ]]; then
  echo "FAIL: Non-GraphQL Content-Type '${content_type:-missing}' on HTTP 200 (request_id=${request_id:-none})" >&2
  exit 1
fi

if ! jq -e 'type == "object"' "$body_file" >/dev/null 2>&1; then
  echo "FAIL: Response body is not a JSON object on HTTP 200 (request_id=${request_id:-none})" >&2
  exit 1
fi

# Tolerate non-compliant "errors": [], fail on non-empty array or non-array errors
if jq -e 'has("errors") and ((.errors | type != "array") or (.errors | length > 0))' "$body_file" >/dev/null; then
  detail="$(summarize_gql_errors)"
  echo "FAIL: GraphQL error(s) in HTTP 200 response (${OPERATION_NAME}, request_id=${request_id:-none}): ${detail}" >&2
  exit 1
fi

# Verify data exists and critical fields resolved non-null
if ! jq -e '(.data | type == "object") and (.data.viewer | type == "object") and (.data.viewer.id | type == "string" and length > 0) and (.data.catalog | type == "object") and (.data.catalog.itemCount | type == "number")' "$body_file" >/dev/null; then
  echo "FAIL: Missing or null critical data fields in ${OPERATION_NAME} (request_id=${request_id:-none})" >&2
  exit 1
fi

echo "OK: ${OPERATION_NAME} healthy (HTTP ${http_status}, request_id=${request_id:-none})"
```

Live test output across all core response scenarios:

```text
healthy                  | EXIT 0 | OK: SyntheticHealthCheck healthy (HTTP 200, request_id=req_healthy_01)
root-null-error          | EXIT 1 | FAIL: GraphQL error(s) in HTTP 200 response (SyntheticHealthCheck, request_id=req_root-null-error_01): INTERNAL_SERVER_ERROR @ viewer: Database connection pool exhausted
partial-critical-error   | EXIT 1 | FAIL: GraphQL error(s) in HTTP 200 response (SyntheticHealthCheck, request_id=req_partial-critical-error_01): DOWNSTREAM_TIMEOUT @ catalog.itemCount: Inventory subgraph timed out after 3000ms
empty-errors-array       | EXIT 0 | OK: SyntheticHealthCheck healthy (HTTP 200, request_id=req_empty-errors-array_01)
waf-html-200             | EXIT 1 | FAIL: Non-GraphQL Content-Type 'text/html; charset=utf-8' on HTTP 200 (request_id=req_waf-html-200_01)
validation-422           | EXIT 1 | FAIL: HTTP 422 on SyntheticHealthCheck (request_id=req_validation-422_01, content_type=application/graphql-response+json; charset=utf-8): GRAPHQL_VALIDATION_FAILED @ (root): Cannot query field "unknownField" on type "Query".
false-positive-text      | EXIT 0 | OK: SyntheticHealthCheck healthy (HTTP 200, request_id=req_false-positive-text_01)
```

## Pattern 2: Playwright `APIRequestContext` Synthetic Check (TypeScript)

Playwright's [`APIRequestContext`](https://playwright.dev/docs/api-testing) (`request.post`) executes GraphQL requests directly from Node.js without launching a browser process, while giving you strict TypeScript assertions, shared proxy/TLS configuration, retries, and structured test reports.

Start with a shared validator module typed against a narrow `HttpResponseLike` interface (`status()`, `headers()`, `text()`). Both Playwright's `APIResponse` (from `request.post`) and Playwright's browser `Response` (from `page.on('response')` or `page.waitForResponse`) satisfy this exact interface, so your API probes and browser tests share one battle-tested validation engine.

```typescript
// graphql-validator.ts
export interface GraphQLErrorItem {
  message?: string;
  locations?: Array<{ line: number; column: number }>;
  path?: Array<string | number>;
  extensions?: {
    code?: string;
    [key: string]: unknown;
  };
}

export interface GraphQLResponsePayload<TData = Record<string, unknown>> {
  data?: TData | null;
  errors?: unknown;
  extensions?: Record<string, unknown>;
}

export interface GraphQLCheckPolicy {
  operationName: string;
  /** Optional dot-paths where non-critical partial degradation is tolerated */
  allowDegradedPaths?: string[];
  /** Optional extensions.code values allowed ONLY on allowDegradedPaths */
  allowDegradedCodes?: string[];
  /** Critical dot-paths inside data that must resolve to non-null values */
  requiredDataPaths?: string[];
  /** Optional hook to fail on domain "errors as data" unions or userErrors */
  assertDomainData?: (data: Record<string, unknown>) => string | null;
}

export interface GraphQLCheckOutcome {
  ok: boolean;
  status: number;
  requestId: string;
  degradedErrors: string[];
  failureReason?: string;
  data?: Record<string, unknown>;
}

/** Matches both Playwright APIResponse and browser Response */
export interface HttpResponseLike {
  status(): number;
  headers(): Record<string, string>;
  text(): Promise<string>;
}

const JSON_CONTENT_TYPE_RE =
  /^application\/(?:graphql-response\+json|json)(?:\s*;|$)/i;

function getHeader(headers: Record<string, string>, name: string): string {
  const target = name.toLowerCase();
  for (const [key, value] of Object.entries(headers)) {
    if (key.toLowerCase() === target) {
      return value;
    }
  }
  return '';
}

function readDotPath(obj: unknown, dotPath: string): unknown {
  let cursor: unknown = obj;
  for (const segment of dotPath.split('.')) {
    if (
      cursor === null ||
      typeof cursor !== 'object' ||
      !Object.prototype.hasOwnProperty.call(cursor, segment)
    ) {
      return undefined;
    }
    cursor = (cursor as Record<string, unknown>)[segment];
  }
  return cursor;
}

function formatErrorItem(rawErr: unknown): string {
  if (!rawErr || typeof rawErr !== 'object') {
    return `MALFORMED_ERROR_ITEM @ (root): ${String(rawErr)}`;
  }
  const err = rawErr as GraphQLErrorItem;
  const code =
    err.extensions &&
    typeof err.extensions === 'object' &&
    typeof err.extensions.code === 'string' &&
    err.extensions.code.length > 0
      ? err.extensions.code
      : 'UNSPECIFIED';
  const path =
    Array.isArray(err.path) && err.path.length > 0
      ? err.path.join('.')
      : '(root)';
  const message =
    typeof err.message === 'string' && err.message.length > 0
      ? err.message
      : 'no message';
  return `${code} @ ${path}: ${message}`;
}

function tryParseJsonObject(raw: string): GraphQLResponsePayload | null {
  try {
    const parsed: unknown = JSON.parse(raw);
    if (parsed !== null && typeof parsed === 'object' && !Array.isArray(parsed)) {
      return parsed as GraphQLResponsePayload;
    }
  } catch {
    // Non-JSON body (e.g., HTML WAF/SSO page or truncated response)
  }
  return null;
}

export async function validateGraphQLResponse(
  response: HttpResponseLike,
  policy: GraphQLCheckPolicy,
): Promise<GraphQLCheckOutcome> {
  const status = response.status();
  const headers = response.headers();
  const contentType = getHeader(headers, 'content-type');
  const requestId =
    getHeader(headers, 'x-request-id') ||
    getHeader(headers, 'traceparent') ||
    'none';
  const rawBody = await response.text();

  const allowsPartial294 =
    status === 294 &&
    Array.isArray(policy.allowDegradedPaths) &&
    policy.allowDegradedPaths.length > 0;

  if (status !== 200 && !allowsPartial294) {
    const maybePayload = JSON_CONTENT_TYPE_RE.test(contentType)
      ? tryParseJsonObject(rawBody)
      : null;
    const errorSummary =
      maybePayload && Array.isArray(maybePayload.errors)
        ? `: ${maybePayload.errors.map(formatErrorItem).join(' | ')}`
        : '';
    return {
      ok: false,
      status,
      requestId,
      degradedErrors: [],
      failureReason: `HTTP ${status} on ${policy.operationName} (content-type=${contentType || 'missing'}, requestId=${requestId})${errorSummary}`,
    };
  }

  if (!JSON_CONTENT_TYPE_RE.test(contentType)) {
    return {
      ok: false,
      status,
      requestId,
      degradedErrors: [],
      failureReason: `Non-GraphQL Content-Type '${contentType || 'missing'}' on HTTP ${status} for ${policy.operationName} (requestId=${requestId})`,
    };
  }

  const payload = tryParseJsonObject(rawBody);
  if (!payload) {
    return {
      ok: false,
      status,
      requestId,
      degradedErrors: [],
      failureReason: `Response body is not a JSON object on HTTP ${status} for ${policy.operationName} (requestId=${requestId})`,
    };
  }

  const degradedErrors: string[] = [];

  if (Object.prototype.hasOwnProperty.call(payload, 'errors')) {
    if (!Array.isArray(payload.errors)) {
      return {
        ok: false,
        status,
        requestId,
        degradedErrors,
        failureReason: `Malformed non-array "errors" field on ${policy.operationName} (requestId=${requestId})`,
      };
    }

    const allowedPaths = new Set(policy.allowDegradedPaths ?? []);
    const allowedCodes = new Set(policy.allowDegradedCodes ?? []);
    const criticalErrors: string[] = [];

    for (const rawItem of payload.errors) {
      const item = (
        rawItem && typeof rawItem === 'object' ? rawItem : {}
      ) as GraphQLErrorItem;
      const pathStr = Array.isArray(item.path) ? item.path.join('.') : '';
      const code =
        item.extensions &&
        typeof item.extensions === 'object' &&
        typeof item.extensions.code === 'string'
          ? item.extensions.code
          : '';
      const formatted = formatErrorItem(rawItem);

      const isToleratedPartial =
        pathStr.length > 0 &&
        allowedPaths.has(pathStr) &&
        (allowedCodes.size === 0 || allowedCodes.has(code));

      if (isToleratedPartial) {
        degradedErrors.push(formatted);
      } else {
        criticalErrors.push(formatted);
      }
    }

    if (criticalErrors.length > 0) {
      return {
        ok: false,
        status,
        requestId,
        degradedErrors,
        failureReason: `GraphQL resolver error(s) in HTTP ${status} response for ${policy.operationName} (requestId=${requestId}): ${criticalErrors.join(' | ')}`,
      };
    }
  }

  if (
    payload.data === undefined ||
    payload.data === null ||
    typeof payload.data !== 'object' ||
    Array.isArray(payload.data)
  ) {
    return {
      ok: false,
      status,
      requestId,
      degradedErrors,
      failureReason: `Missing or null "data" object on ${policy.operationName} (requestId=${requestId})`,
    };
  }

  const dataObj = payload.data as Record<string, unknown>;

  for (const requiredPath of policy.requiredDataPaths ?? []) {
    const val = readDotPath(dataObj, requiredPath);
    if (val === undefined || val === null) {
      return {
        ok: false,
        status,
        requestId,
        degradedErrors,
        failureReason: `Required field data.${requiredPath} is null or missing on ${policy.operationName} (requestId=${requestId})`,
      };
    }
  }

  if (policy.assertDomainData) {
    const domainFailure = policy.assertDomainData(dataObj);
    if (domainFailure) {
      return {
        ok: false,
        status,
        requestId,
        degradedErrors,
        failureReason: `Domain error in data on ${policy.operationName} (requestId=${requestId}): ${domainFailure}`,
      };
    }
  }

  return {
    ok: true,
    status,
    requestId,
    degradedErrors,
    data: dataObj,
  };
}
```

Now plug `validateGraphQLResponse` into a Playwright `@playwright/test` API synthetic spec. Notice how the strict check rejects any resolver error or domain union error, while the partial-degradation check tolerates a cold recommendations cache without failing the checkout path (recording a structured test annotation instead):

```typescript
// graphql-synthetic.spec.ts
import { test, expect } from '@playwright/test';
import { validateGraphQLResponse } from './graphql-validator';

const GRAPHQL_URL = process.env.GRAPHQL_ENDPOINT ?? 'https://api.example.com/graphql';
const SYNTH_TOKEN = process.env.GRAPHQL_SYNTH_TOKEN ?? '';

const HEALTH_QUERY = `
  query SyntheticHealthCheck {
    viewer { id plan }
    catalog { itemCount }
    checkoutPreview {
      __typename
      ... on CheckoutPreview { currency subtotalCents }
      ... on RateLimitedError { message retryAfterSeconds }
    }
  }
`;

test('core GraphQL resolvers succeed with zero errors and valid domain payload', async ({ request }) => {
  const response = await request.post(GRAPHQL_URL, {
    timeout: 10_000,
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/graphql-response+json, application/json;q=0.9',
      ...(SYNTH_TOKEN ? { Authorization: `Bearer ${SYNTH_TOKEN}` } : {}),
    },
    data: {
      operationName: 'SyntheticHealthCheck',
      query: HEALTH_QUERY,
      variables: {},
    },
  });

  const outcome = await validateGraphQLResponse(response, {
    operationName: 'SyntheticHealthCheck',
    requiredDataPaths: ['viewer.id', 'catalog.itemCount', 'checkoutPreview.__typename'],
    assertDomainData: (data) => {
      const preview = data.checkoutPreview as {
        __typename?: string;
        message?: string;
      };
      if (preview.__typename !== 'CheckoutPreview') {
        return `${preview.__typename ?? 'UnknownType'}: ${preview.message ?? 'unexpected union branch'}`;
      }
      return null;
    },
  });

  expect(outcome.ok, outcome.failureReason).toBe(true);
});

test('catalog stays green when optional recommendations resolver degrades', async ({ request }, testInfo) => {
  const response = await request.post(GRAPHQL_URL, {
    timeout: 10_000,
    headers: {
      'Content-Type': 'application/json',
      Accept: 'application/graphql-response+json, application/json;q=0.9',
      ...(SYNTH_TOKEN ? { Authorization: `Bearer ${SYNTH_TOKEN}` } : {}),
    },
    data: {
      operationName: 'CatalogWithRecommendations',
      query: `
        query CatalogWithRecommendations {
          viewer { id }
          catalog { itemCount }
          recommendations { sku }
        }
      `,
    },
  });

  const outcome = await validateGraphQLResponse(response, {
    operationName: 'CatalogWithRecommendations',
    requiredDataPaths: ['viewer.id', 'catalog.itemCount'],
    allowDegradedPaths: ['recommendations'],
    allowDegradedCodes: ['RECOMMENDATIONS_DEGRADED'],
  });

  if (outcome.degradedErrors.length > 0) {
    testInfo.annotations.push({
      type: 'graphql-partial-degradation',
      description: `${outcome.degradedErrors.join(' | ')} (requestId=${outcome.requestId})`,
    });
  }

  expect(outcome.ok, outcome.failureReason).toBe(true);
});
```

Running `validateGraphQLResponse` locally against all 9 mock server scenarios produced:

```text
healthy                  | PASS | ok
root-null-error          | FAIL | GraphQL resolver error(s) in HTTP 200 response for SyntheticHealthCheck (requestId=req_root-null-error_01): INTERNAL_SERVER_ERROR @ viewer: Database connection pool exhausted
partial-critical-error   | FAIL | GraphQL resolver error(s) in HTTP 200 response for SyntheticHealthCheck (requestId=req_partial-critical-error_01): DOWNSTREAM_TIMEOUT @ catalog.itemCount: Inventory subgraph timed out after 3000ms
partial-294-draft        | FAIL | HTTP 294 on SyntheticHealthCheck (content-type=application/graphql-response+json; charset=utf-8, requestId=req_partial-294-draft_01): DOWNSTREAM_TIMEOUT @ catalog.itemCount: Inventory subgraph timed out after 3000ms
empty-errors-array       | PASS | ok
waf-html-200             | FAIL | Non-GraphQL Content-Type 'text/html; charset=utf-8' on HTTP 200 for SyntheticHealthCheck (requestId=req_waf-html-200_01)
validation-422           | FAIL | HTTP 422 on SyntheticHealthCheck (content-type=application/graphql-response+json; charset=utf-8, requestId=req_validation-422_01): GRAPHQL_VALIDATION_FAILED @ (root): Cannot query field "unknownField" on type "Query".
domain-union-error       | FAIL | Domain error in data on SyntheticHealthCheck (requestId=req_domain-union-error_01): RateLimitedError: Synthetic probe quota exceeded
false-positive-text      | PASS | ok
```

## Pattern 3: Catching Silent HTTP 200 GraphQL Errors in Browser SPA Checks

Direct API probes verify your GraphQL gateway in isolation, but real single-page applications (SPAs) often send persisted query hashes, batched queries, or session cookies that differ from an isolated API check. Even worse, frontend clients like Apollo Client (`errorPolicy: 'all'`) and Relay often swallow partial HTTP 200 resolver errors and render a cached widget or an empty panel. A browser test that only asserts `await expect(page.getByRole('heading')).toBeVisible()` passes while the billing or pricing resolver is silently failing for every user.

```mermaid
sequenceDiagram
    participant T as Playwright Browser Check
    participant B as Chromium Page (SPA)
    participant G as GraphQL Gateway
    participant D as Billing Subgraph

    T->>T: Attach page.on("response") GraphQL inspector
    T->>B: Navigate to /dashboard
    B->>G: POST /graphql (operationName: DashboardOverview)
    G->>D: Resolve viewer.billingSummary
    D--xG: Connection timeout (3000ms)
    G-->>B: HTTP 200 OK with partial data and errors array
    B->>B: SPA hides billing panel and renders rest of dashboard
    T->>B: Wait for dashboard heading (DOM assertion passes)
    T->>T: Flush pending GraphQL response inspections
    T--xT: FAIL synthetic check with DOWNSTREAM_TIMEOUT @ viewer.billingSummary and x-request-id
```

In standalone Playwright Test (`@playwright/test`), attach a `page.on('response', ...)` listener *before* navigating so every `/graphql` call triggered anywhere in the journey is inspected:

```typescript
// spa-graphql-guard.spec.ts
import { test, expect, type Page, type Response } from '@playwright/test';
import { validateGraphQLResponse } from './graphql-validator';

const GRAPHQL_PATH_RE = /\/graphql(?:\?|$)/;

function attachGraphQLGuard(
  page: Page,
  options: { allowDegradedPaths?: string[]; allowDegradedCodes?: string[] } = {},
) {
  const pendingChecks: Array<Promise<void>> = [];
  const failures: string[] = [];

  const onResponse = (response: Response) => {
    const req = response.request();
    // If your SPA also sends persisted GraphQL queries over GET, allow GET for fetch/xhr resource types too
    if (req.method() !== 'POST' || !GRAPHQL_PATH_RE.test(response.url())) {
      return;
    }

    let operationName = 'UnnamedOperation';
    try {
      const postJson = req.postDataJSON() as { operationName?: string } | null;
      if (postJson && typeof postJson.operationName === 'string') {
        operationName = postJson.operationName;
      }
    } catch {
      // Non-JSON or empty POST payload; validator will still inspect response
    }

    const task = (async () => {
      try {
        const outcome = await validateGraphQLResponse(response, {
          operationName,
          allowDegradedPaths: options.allowDegradedPaths,
          allowDegradedCodes: options.allowDegradedCodes,
        });
        if (!outcome.ok && outcome.failureReason) {
          failures.push(outcome.failureReason);
        }
      } catch (err) {
        // Guard against page teardown races while reading response bodies
        failures.push(
          `Failed reading GraphQL response for ${operationName}: ${(err as Error).message}`,
        );
      }
    })();

    pendingChecks.push(task);
  };

  page.on('response', onResponse);

  return {
    async assertNoGraphQLErrors() {
      page.off('response', onResponse);
      await Promise.all(pendingChecks);
      expect(
        failures,
        `Silent GraphQL error(s) detected during browser journey:\n${failures.join('\n')}`,
      ).toEqual([]);
    },
  };
}

test('dashboard SPA loads without silent HTTP 200 GraphQL resolver errors', async ({ page }) => {
  const gqlGuard = attachGraphQLGuard(page, {
    allowDegradedPaths: ['recommendations'],
    allowDegradedCodes: ['RECOMMENDATIONS_DEGRADED'],
  });

  await page.goto('https://app.example.com/dashboard', { waitUntil: 'domcontentloaded' });
  await expect(page.getByTestId('dashboard-shell')).toBeVisible({ timeout: 15_000 });

  // Wait for key GraphQL-backed UI elements, then assert zero silent resolver errors
  await expect(page.getByTestId('catalog-summary')).toBeVisible({ timeout: 10_000 });
  await gqlGuard.assertNoGraphQLErrors();
});
```

If your SPA requires pre-authenticated session storage before hitting GraphQL-backed routes, pair this pattern with [How to Restore Session Storage for Playwright Synthetic Checks](https://oneuptime.com/blog/post/2026-11-15-how-to-restore-session-storage-for-playwright-synthetic-checks/view).

## Pattern 4: Detecting GraphQL HTTP 200 Errors in OneUptime (`18.3.0`)

OneUptime gives you three distinct monitor types for GraphQL synthetic monitoring depending on whether you want high-frequency zero-code probes, multi-step scripted API checks with custom metrics, or full Chromium/Firefox browser journeys:

```mermaid
flowchart TB
    Q["What does your GraphQL check need?"] --> M1["Single-operation high-frequency probe"]
    Q --> M2["Multi-step auth, extensions.code classification, custom metrics"]
    Q --> M3["Real SPA browser journey with screenshots"]

    M1 --> O1["OneUptime API Monitor (POST JSON + JavaScript Expression criteria)"]
    M2 --> O2["OneUptime Custom Code Monitor (axios + oneuptime.captureMetric)"]
    M3 --> O3["OneUptime Synthetic Monitor (Playwright page.waitForResponse + masked screenshots)"]

    O1 --> R["Evaluate Online/Offline criteria and route incidents"]
    O2 --> R
    O3 --> R
```

### Option A: OneUptime API Monitor (Fast, Zero-Code, Built-In Criteria)

For a single read-only GraphQL health query running every minute from [multi-region probes](https://oneuptime.com/blog/post/2026-09-06-oneuptime-multi-region-probes/view), a [OneUptime API Monitor](https://oneuptime.com/docs/en/monitor/api-monitor) is the lightest option.

1. Store your dedicated read-only synthetic bearer token as a [OneUptime Monitor Secret](https://oneuptime.com/docs/en/monitor/monitor-secrets) (for example `GraphqlSynthToken`) and grant this monitor access to it. For a full walkthrough of least-privilege secret configuration, see [How to Create an Authenticated API Monitor in OneUptime](https://oneuptime.com/blog/post/2026-09-06-authenticated-oneuptime-api-monitor/view).
2. Configure the monitor request target under **Monitor Target** (and **More fields**):
   - **API Request Type:** `POST`
   - **API URL:** `https://api.example.com/graphql`
   - **Request Headers:**
     ```text
     Content-Type: application/json
     Accept: application/graphql-response+json, application/json;q=0.9
     Authorization: Bearer {{monitorSecrets.GraphqlSynthToken}}
     ```
   - **Request Body Format:** `JSON`
   - **Request Body:**
     ```json
     {
       "operationName": "SyntheticHealthCheck",
       "query": "query SyntheticHealthCheck { viewer { id plan } catalog { itemCount } }",
       "variables": {}
     }
     ```

3. **Watch out for missing placeholders and unescaped quotes in JavaScript Expressions:**
   In OneUptime's [JavaScript Expression](https://oneuptime.com/docs/en/monitor/javascript-expression) criteria (`JavaScriptExpressionValues.ts` and `VMAPI.ts` in OneUptime `18.3.0`), `{{var}}` placeholders are substituted as plain text before the expression runs in the sandbox. If a path does not exist in the JSON response, OneUptime leaves the placeholder text literal as written, causing a syntax error (so the filter evaluates to unmatched). Worse, string values are not escaped, so interpolating `"{{responseHeaders.content-type}}"` directly inside double quotes breaks with a `SyntaxError` if a server returns an RFC 9110 quoted parameter such as `application/json; charset="utf-8"`.

   Because a healthy GraphQL response **omits** the `"errors"` key and headers can contain quotes, pass the whole `{{responseHeaders}}` and `{{responseBody}}` objects (which OneUptime serializes with `JSON.stringify`) into inline arrow functions and inspect them safely in JavaScript.

4. **Order your criteria top-to-bottom (first match wins):**

   - **Criterion 1: Online (Match Condition: All filters must match; Filter Condition: `Evaluates To True`)**
     1. **JavaScript Expression** (HTTP status):
        ```javascript
        {{responseStatusCode}} === 200
        ```
     2. **JavaScript Expression** (GraphQL JSON `Content-Type`; header names are lower-cased by OneUptime and passed as a JSON object so quoted parameters like `charset="utf-8"` never break string quoting):
        ```javascript
        ((h) => Boolean(h && typeof h === "object" && /^application\/(?:graphql-response\+json|json)(?:\s*;|$)/i.test(String(h["content-type"] || ""))))({{responseHeaders}})
        ```
     3. **JavaScript Expression** (No `errors`, non-null `data` object, critical fields present):
        ```javascript
        ((b) => typeof b === "object" && b !== null && !Array.isArray(b) && b.data !== undefined && b.data !== null && typeof b.data === "object" && !Array.isArray(b.data) && (b.errors === undefined || (Array.isArray(b.errors) && b.errors.length === 0)) && Boolean(b.data.viewer && typeof b.data.viewer.id === "string" && b.data.viewer.id.length > 0 && b.data.catalog && typeof b.data.catalog.itemCount === "number"))({{responseBody}})
        ```

   - **Criterion 2: Offline (Catch-All, creates incident)**
     1. **JavaScript Expression** (`Evaluates To True`):
        ```javascript
        true
        ```

Why this two-criterion layout is airtight (verified against OneUptime `18.3.0`'s `JavaScriptExpressionValues.getStorageMap` + `VMUtil.replaceValueInPlace` behavior):

- **Healthy GraphQL `200` (with `errors` omitted or `"errors": []`, even with `charset="utf-8"`):** All three Online filters return `true` -> **Operational**.
- **Resolver error `200` (`data: null` or partial `data` + non-empty `errors`):** Filter 3 returns `false` -> Online does not match -> Criterion 2 (`true`) marks the monitor **Offline**.
- **WAF or SSO HTML page on HTTP `200`:** `Content-Type` fails Filter 2, and non-JSON HTML causes Filter 3 to throw a sandbox syntax error (treated as unmatched) -> Criterion 2 marks the monitor **Offline**.
- **Empty `200` body or `400`/`422`/`503`:** Online does not match -> Criterion 2 marks the monitor **Offline**.

**Debouncing transient blips without breaking fail-closed evaluation:** Do **not** enable **Evaluate this criteria over a period of time** on Criterion 2's `true` catch-all filter. In OneUptime `18.3.0` (`MonitorCriteriaEvaluator.ts` `judgeMatchHistoryFilters`), over-time filters are evaluated and recorded on every check before criteria short-circuiting, so a constant `true` filter records `matched` on healthy checks too and **All Values** fires immediately on the very first transient blip. Instead, to ride out a single rolling-restart blip while keeping fail-closed `Online` -> `Offline (true)` behavior, combine the three Online checks into **one atomic JavaScript Expression** on Criterion 1 (**Online**) and enable **Evaluate this criteria over a period of time** using **Any Value** over a window spanning 2 to 3 check intervals (keeping Criterion 2 `true` without an over-time window):

```javascript
{{responseStatusCode}} === 200 && ((h) => Boolean(h && typeof h === "object" && /^application\/(?:graphql-response\+json|json)(?:\s*;|$)/i.test(String(h["content-type"] || ""))))({{responseHeaders}}) && ((b) => typeof b === "object" && b !== null && !Array.isArray(b) && b.data !== undefined && b.data !== null && typeof b.data === "object" && !Array.isArray(b.data) && (b.errors === undefined || (Array.isArray(b.errors) && b.errors.length === 0)) && Boolean(b.data.viewer && typeof b.data.viewer.id === "string" && b.data.viewer.id.length > 0 && b.data.catalog && typeof b.data.catalog.itemCount === "number"))({{responseBody}})
```

With **Any Value** on that single atomic Online expression, a lone transient failure still finds a healthy check inside the grace window and stays **Operational**; once every check across the entire window fails (whether HTTP `502`, HTTP `200` HTML, or HTTP `200` GraphQL `errors[]`), Online stops matching and Criterion 2 (`true`) declares the monitor **Offline**.

### Option B: OneUptime Custom Code Monitor (Multi-Step Auth + Custom Metrics)

When your GraphQL endpoint needs a runtime OAuth token exchange before querying, needs partial-degradation rules by `extensions.code`, or needs to chart GraphQL resolver error counts in OneUptime Metric Explorer, use a [OneUptime Custom Code Monitor](https://oneuptime.com/docs/en/monitor/custom-code-monitor).

Keep these verified OneUptime `18.3.0` Custom Code sandbox rules in mind:
- Use the pre-declared `axios` global (`fetch` is unavailable, and `axios` does not follow redirects so always call the final endpoint URL).
- Use `console.log(...)` for run logs (`console.error` is not defined in the Custom Code sandbox).
- Never use reserved attribute keys (such as `service.name`, `host.name`, or `oneuptime.*`) in `oneuptime.captureMetric(name, value, attributes)`.

```javascript
// OneUptime Custom Code Monitor script (verified against OneUptime 18.3.0)
const GRAPHQL_URL = "https://api.example.com/graphql";
const TOKEN = "{{monitorSecrets.GraphqlSynthToken}}";

const ALLOWED_DEGRADED_PATHS = new Set(["recommendations"]);
const ALLOWED_DEGRADED_CODES = new Set(["RECOMMENDATIONS_DEGRADED"]);

const query = `
  query SyntheticCatalogCheck {
    viewer { id }
    catalog { itemCount }
    recommendations { sku }
  }
`;

let res;
try {
  res = await axios.post(
    GRAPHQL_URL,
    {
      operationName: "SyntheticCatalogCheck",
      query,
      variables: {},
    },
    {
      timeout: 10000,
      headers: {
        "Content-Type": "application/json",
        Accept: "application/graphql-response+json, application/json;q=0.9",
        Authorization: `Bearer ${TOKEN}`,
      },
    },
  );
} catch (err) {
  const status = err.response ? err.response.status : "NETWORK_ERROR";
  const reqId =
    (err.response && err.response.headers && err.response.headers["x-request-id"]) ||
    "none";
  const bodyErrors =
    err.response && err.response.data && Array.isArray(err.response.data.errors)
      ? err.response.data.errors
          .map((e) => {
            if (!e || typeof e !== "object") {
              return `MALFORMED_ERROR_ITEM: ${String(e)}`;
            }
            const code =
              (e.extensions && typeof e.extensions === "object" && e.extensions.code) ||
              "UNSPECIFIED";
            return `${code}: ${e.message || "no message"}`;
          })
          .join(" | ")
      : err.message;
  oneuptime.captureMetric("graphql.error.count", 1, {
    operation: "SyntheticCatalogCheck",
    category: "http_or_request_error",
  });
  throw new Error(`GraphQL HTTP ${status} (requestId=${reqId}): ${bodyErrors}`);
}

const contentType = String((res.headers && res.headers["content-type"]) || "");
const requestId = String((res.headers && res.headers["x-request-id"]) || "none");
const allowsPartial294 = res.status === 294 && ALLOWED_DEGRADED_PATHS.size > 0;

if (res.status !== 200 && !allowsPartial294) {
  oneuptime.captureMetric("graphql.error.count", 1, {
    operation: "SyntheticCatalogCheck",
    category: "unexpected_http_status",
  });
  throw new Error(
    `Unexpected GraphQL HTTP ${res.status} (content-type='${contentType || "missing"}', requestId=${requestId})`,
  );
}

if (!/^application\/(?:graphql-response\+json|json)(?:\s*;|$)/i.test(contentType)) {
  oneuptime.captureMetric("graphql.error.count", 1, {
    operation: "SyntheticCatalogCheck",
    category: "unexpected_content_type",
  });
  throw new Error(
    `Non-GraphQL Content-Type '${contentType || "missing"}' on HTTP ${res.status} (requestId=${requestId})`,
  );
}

const payload = res.data;
if (!payload || typeof payload !== "object" || Array.isArray(payload)) {
  throw new Error(`Non-object GraphQL JSON payload (requestId=${requestId})`);
}

const criticalErrors = [];
const degradedErrors = [];

if (Object.prototype.hasOwnProperty.call(payload, "errors")) {
  if (!Array.isArray(payload.errors)) {
    throw new Error(`Malformed non-array errors field (requestId=${requestId})`);
  }
  for (const rawItem of payload.errors) {
    if (!rawItem || typeof rawItem !== "object") {
      criticalErrors.push(`MALFORMED_ERROR_ITEM @ (root): ${String(rawItem)}`);
      continue;
    }
    const path = Array.isArray(rawItem.path) ? rawItem.path.join(".") : "(root)";
    const code =
      (rawItem.extensions &&
        typeof rawItem.extensions === "object" &&
        typeof rawItem.extensions.code === "string" &&
        rawItem.extensions.code) ||
      "UNSPECIFIED";
    const summary = `${code} @ ${path}: ${rawItem.message || "no message"}`;
    if (ALLOWED_DEGRADED_PATHS.has(path) && ALLOWED_DEGRADED_CODES.has(code)) {
      degradedErrors.push(summary);
    } else {
      criticalErrors.push(summary);
    }
  }
}

oneuptime.captureMetric("graphql.error.count", criticalErrors.length, {
  operation: "SyntheticCatalogCheck",
  category: "critical_resolver",
});
oneuptime.captureMetric("graphql.degraded.count", degradedErrors.length, {
  operation: "SyntheticCatalogCheck",
  category: "partial_degraded",
});

if (criticalErrors.length > 0) {
  throw new Error(
    `GraphQL resolver failure on HTTP ${res.status} (requestId=${requestId}): ${criticalErrors.join(" | ")}`,
  );
}

if (
  !payload.data ||
  typeof payload.data !== "object" ||
  Array.isArray(payload.data) ||
  !payload.data.viewer ||
  typeof payload.data.viewer.id !== "string" ||
  payload.data.viewer.id.length === 0 ||
  !payload.data.catalog ||
  typeof payload.data.catalog.itemCount !== "number"
) {
  throw new Error(`Missing critical data fields in SyntheticCatalogCheck (requestId=${requestId})`);
}

console.log(
  `SyntheticCatalogCheck passed (requestId=${requestId}, items=${payload.data.catalog.itemCount}, degraded=${degradedErrors.length})`,
);

return {
  data: {
    healthy: true,
    itemCount: payload.data.catalog.itemCount,
    degradedCount: degradedErrors.length,
    requestId,
  },
};
```

You can also attach a OneUptime **Result Value** criterion with **Field Path** set to `degradedCount` and condition **Greater Than** `0` to mark the monitor **Degraded** (without waking on-call) whenever optional subgraphs fail while the critical path stays operational.

### Option C: OneUptime Synthetic Monitor (Playwright Browser Journey)

In [OneUptime Synthetic Monitors](https://oneuptime.com/docs/en/monitor/synthetic-monitor) (`18.3.0`), scripts run inside an isolated browser Web Worker communicating with Chromium or Firefox over a capability broker (`PlaywrightCapabilityBroker.ts`). Two sandbox rules directly affect how you intercept GraphQL traffic:

1. **`page.on('response', ...)` and function predicates are not supported** across the worker isolation boundary. Calling `page.on(...)` or passing a callback function to `page.waitForResponse((res) => ...)` throws an error.
2. **Use `page.waitForResponse` with a `RegExp` or URL string matcher** instead. Register the `waitForResponse` promise *before* triggering the navigation or button click so there is no race condition. The returned response proxy supports `response.status()`, `response.headers()`, `response.request().postDataJSON()`, and `await response.text()`.

```javascript
// OneUptime Synthetic Monitor script (Chromium / Firefox, OneUptime 18.3.0)
// Pre-declared globals: page, screenshots, browserType, screenSizeType, oneuptime

await page.setDefaultTimeout(12000);
await page.setDefaultNavigationTimeout(15000);

const GRAPHQL_URL_RE = /\/graphql(?:\?|$)/;
const WAIT_TIMEOUT_MS = 15000;
const waitDeadline = Date.now() + WAIT_TIMEOUT_MS;

// Register the GraphQL response wait BEFORE triggering navigation
const initialResponsePromise = page.waitForResponse(GRAPHQL_URL_RE, {
  timeout: WAIT_TIMEOUT_MS,
});
// Prevent an unhandled rejection if page.goto() throws before we await the wait promise
initialResponsePromise.catch(() => {});

try {
  await page.goto("https://app.example.com/dashboard", {
    waitUntil: "domcontentloaded",
  });

  // Skip cross-origin CORS preflight OPTIONS responses before reading the GraphQL POST
  let gqlResponse = await initialResponsePromise;
  while (gqlResponse.request().method() === "OPTIONS") {
    const remaining = waitDeadline - Date.now();
    if (remaining <= 0) {
      throw new Error("Timed out waiting for GraphQL response after CORS preflight");
    }
    gqlResponse = await page.waitForResponse(GRAPHQL_URL_RE, { timeout: remaining });
  }

  const status = gqlResponse.status();
  const headers = gqlResponse.headers();
  const contentType = String(headers["content-type"] || "");
  const requestId = String(headers["x-request-id"] || "none");

  let operationName = "DashboardQuery";
  try {
    // Promise.resolve guards against RPC fallback if the request had a non-JSON body
    const reqBody = await Promise.resolve(gqlResponse.request().postDataJSON());
    if (reqBody && typeof reqBody.operationName === "string") {
      operationName = reqBody.operationName;
    }
  } catch {
    // Ignore if request had no JSON body
  }

  const isGraphQLJson = /^application\/(?:graphql-response\+json|json)(?:\s*;|$)/i.test(
    contentType,
  );
  const rawText = await gqlResponse.text();

  const formatErrors = (errors) =>
    errors
      .map((err) => {
        if (!err || typeof err !== "object") {
          return `MALFORMED_ERROR_ITEM @ (root): ${String(err)}`;
        }
        const code =
          (err.extensions &&
            typeof err.extensions === "object" &&
            typeof err.extensions.code === "string" &&
            err.extensions.code) ||
          "UNSPECIFIED";
        const path = Array.isArray(err.path) && err.path.length > 0 ? err.path.join(".") : "(root)";
        return `${code} @ ${path}: ${err.message || "no message"}`;
      })
      .join(" | ");

  if (status !== 200) {
    let errorDetail = "";
    if (isGraphQLJson) {
      try {
        const errPayload = JSON.parse(rawText);
        if (errPayload && typeof errPayload === "object" && Array.isArray(errPayload.errors)) {
          errorDetail = `: ${formatErrors(errPayload.errors)}`;
        }
      } catch {
        // Non-JSON body on error status
      }
    }
    throw new Error(
      `Unexpected GraphQL HTTP ${status} (${contentType || "missing"}) for ${operationName} (requestId=${requestId})${errorDetail}`,
    );
  }

  if (!isGraphQLJson) {
    throw new Error(
      `Non-GraphQL Content-Type '${contentType || "missing"}' on HTTP 200 for ${operationName} (requestId=${requestId})`,
    );
  }

  let payload;
  try {
    payload = JSON.parse(rawText);
  } catch {
    throw new Error(
      `Malformed GraphQL JSON for ${operationName} on HTTP 200 (requestId=${requestId})`,
    );
  }

  if (!payload || typeof payload !== "object" || Array.isArray(payload)) {
    throw new Error(
      `Non-object GraphQL JSON for ${operationName} on HTTP 200 (requestId=${requestId})`,
    );
  }

  if (Object.prototype.hasOwnProperty.call(payload, "errors")) {
    if (!Array.isArray(payload.errors)) {
      throw new Error(
        `Non-array errors field in ${operationName} (requestId=${requestId})`,
      );
    }
    if (payload.errors.length > 0) {
      throw new Error(
        `Silent GraphQL HTTP 200 error in ${operationName} (requestId=${requestId}): ${formatErrors(payload.errors)}`,
      );
    }
  }

  if (!payload.data || typeof payload.data !== "object" || Array.isArray(payload.data)) {
    throw new Error(
      `Null or missing data object in ${operationName} (requestId=${requestId})`,
    );
  }

  await page.waitForSelector('[data-testid="dashboard-shell"]', { timeout: 10000 });
  oneuptime.captureMetric("graphql.spa.check.ok", 1, {
    operation: operationName,
    browser: browserType,
  });

  return {
    data: { operationName, requestId, status: "ok" },
  };
} catch (err) {
  // Capture a masked failure screenshot via the pre-declared screenshots map
  screenshots["graphql-failure"] = await page.screenshot({
    type: "jpeg",
    quality: 80,
    mask: [
      page.locator('input[type="password"]'),
      page.locator("[data-sensitive]"),
    ],
    maskColor: "#111827",
  });
  throw err;
}
```

Because failure screenshots can be sent straight to Slack, email, and incident pages, always mask sensitive DOM fields when capturing failure state. See [How to Mask Sensitive Fields in Synthetic Monitor Failure Screenshots](https://oneuptime.com/blog/post/2026-12-04-mask-sensitive-fields-synthetic-monitor-failure-screenshots/view) for full redaction patterns including Shadow DOM and cross-origin iframes.

## Choosing the Right Pattern

| Pattern | Runtime Overhead | Catches HTTP 200 `errors[]` & Null `data` | Supports Partial-Error Policy | Catches Silent SPA UI Failures | Best Use Case |
| --- | --- | --- | --- | --- | --- |
| `curl` + `jq` script | Lowest (ms) | Yes | Limited (requires custom `jq` filters) | No | CI deploy gates, CronJobs, container health scripts |
| Playwright `APIRequestContext` | Low (Node.js only) | Yes | Yes (full TypeScript policy + annotations) | No | Scheduled API synthetic suites in GitHub Actions / K8s |
| Playwright Browser (`page.on('response')`) | High (Chromium/Firefox) | Yes (every `/graphql` call in journey) | Yes | Yes | Full end-to-end SPA synthetic suites |
| OneUptime API Monitor | Lowest (managed probe) | Yes (via `({{responseBody}})` JS Expression) | Basic (boolean criteria) | No | High-frequency (1 min) multi-region GraphQL uptime checks |
| OneUptime Custom Code Monitor | Low (JS sandbox + `axios`) | Yes | Yes + custom metrics + `Degraded` criteria | No | Authenticated multi-step GraphQL probes with `extensions.code` routing |
| OneUptime Synthetic Monitor | High (managed browser) | Yes (`page.waitForResponse` RegExp matcher) | Yes + masked failure screenshots | Yes | Business-critical browser journeys backed by GraphQL |

## Production Hardening Checklist

Before wiring a GraphQL synthetic check to on-call paging, run through these five safeguards:

1. **Use a dedicated read-only synthetic query:** Never run production mutations purely to test uptime. Query a cheap, representative field on each critical backing dependency (auth/viewer, primary DB, core subgraph) without triggering heavy table scans.
2. **Prevent false greens from CDN or APQ caching:** If a CDN caches GraphQL `GET` requests, use `POST` or include a cache-busting variable/header policy agreed upon with your gateway team so probes actually reach your resolvers.
3. **Never leak tokens or PII in failure messages:** Pass credentials via Monitor Secrets or environment variables, and restrict error strings to `operationName`, `extensions.code`, `path`, sanitized `message`, and `x-request-id` / `traceparent`.
4. **Stage-test all 6 failure shapes before enabling paging:** Verify your monitor fails on `data: null` + HTTP 200, partial critical resolver error + HTTP 200, HTML WAF/login page + HTTP 200, `400`/`422` validation error, and domain `__typename` error, and passes cleanly on `"errors": []` and text fields containing the word `"errors"`.
5. **Pair multi-region probes with sustained failure windows:** A single probe network blip should not wake an engineer at 3 AM, while two consecutive failures across regions on a `200 OK` GraphQL resolver error should open an incident immediately.

## Official Documentation and References

- [GraphQL Specification (September 2026) - Section 7: Response](https://spec.graphql.org/September2026/)
- [GraphQL-over-HTTP Specification (September 2026 Edition)](https://http-spec.graphql.org/September2026/)
- [GraphQL.org - Common HTTP Errors and How to Debug Them](https://www.graphql.org/learn/debug-errors/)
- [Playwright Documentation - API Testing](https://playwright.dev/docs/api-testing)
- [OneUptime Documentation - API Monitor](https://oneuptime.com/docs/en/monitor/api-monitor)
- [OneUptime Documentation - JavaScript Expressions](https://oneuptime.com/docs/en/monitor/javascript-expression)
- [OneUptime Documentation - Custom Code Monitor](https://oneuptime.com/docs/en/monitor/custom-code-monitor)
- [OneUptime Documentation - Synthetic Monitor](https://oneuptime.com/docs/en/monitor/synthetic-monitor)
- [OneUptime Documentation - Monitor Secrets](https://oneuptime.com/docs/en/monitor/monitor-secrets)
