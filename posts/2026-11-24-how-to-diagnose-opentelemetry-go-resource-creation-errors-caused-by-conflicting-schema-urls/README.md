# How to Diagnose OpenTelemetry Go Resource Creation Errors Caused by Conflicting Schema URLs

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: OpenTelemetry, Observability, Go

Description: Identify which Go resource detectors supply incompatible schema URLs, handle the wrapped error correctly, and verify a compatible resource before configuring providers.

An application can report `conflicting Schema URL` from `resource.New` even though its initialization code never calls `resource.Merge`. Resource creation combines the resources returned by its configured detectors. Two different, nonempty schema URLs make that combination a conflict. The error concerns telemetry metadata compatibility; changing an OTLP endpoint will not fix it. [Go resource API](https://pkg.go.dev/go.opentelemetry.io/otel/sdk/resource).

Start by identifying the inputs that disagree. An SDK version, a detector module version, and a semantic-conventions version are separate pieces of information. Comparing their version numbers alone does not establish compatibility.

## Recognize the failure correctly

A resource schema URL identifies the conventions associated with its attributes. Schema changes can include attribute renames, so choosing a different URL does not itself transform the data. [Telemetry schema model](https://opentelemetry.io/docs/specs/otel/schemas/).

The Go merge rules accept equal URLs, or an empty URL combined with a nonempty one. Different nonempty URLs produce `resource.ErrSchemaURLConflict`. Current Go resource APIs can return a merged resource along with that error; the result has an empty schema URL and may contain attributes whose conventions need reconciliation. A non-nil resource therefore does not prove initialization succeeded. [Merge contract](https://pkg.go.dev/go.opentelemetry.io/otel/sdk/resource#Merge).

Use `errors.Is(err, resource.ErrSchemaURLConflict)` rather than matching the entire error string. Initialization can wrap errors and report multiple detector failures together. Distinguish a schema conflict from `ErrPartialResource`, which indicates incomplete detector information. Both may be present. [Go error inspection](https://pkg.go.dev/errors#Is), [detector error handling](https://github.com/open-telemetry/opentelemetry-go/blob/main/sdk/resource/auto.go).

## Make the conflicting producers visible

This complete diagnostic program uses two local detectors, so it requires no cloud metadata endpoint. Run it inside a scratch Go module with a compatible `go.opentelemetry.io/otel/sdk` dependency installed:

```go
package main

import (
    "context"
    "errors"
    "fmt"

    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/sdk/resource"
)

func main() {
    ctx := context.Background()
    detectors := []resource.Detector{
        resource.StringDetector(
            "https://opentelemetry.io/schemas/1.17.0",
            attribute.Key("host.name"),
            func() (string, error) { return "node-a", nil },
        ),
        resource.StringDetector(
            "https://opentelemetry.io/schemas/1.21.0",
            attribute.Key("service.name"),
            func() (string, error) { return "checkout-api", nil },
        ),
    }
    for i, detector := range detectors {
        part, err := detector.Detect(ctx)
        fmt.Printf("detector=%d schema=%q error=%v\n",
            i, part.SchemaURL(), err)
    }
    combined, err := resource.New(ctx, resource.WithDetectors(detectors...))
    fmt.Printf("conflict=%t final-schema=%q\n",
        errors.Is(err, resource.ErrSchemaURLConflict), combined.SchemaURL())
}
```

The expected final line is `conflict=true final-schema=""`. The two historical schema URLs deliberately create the mismatch; they are not recommended versions for a new deployment.

Apply the same isolation technique to the application's actual detector list in a diagnostic build. Run each detector separately, record its name, `SchemaURL()`, and error, then reproduce the full combination in its original order. Re-running cloud detectors can perform network requests, so use a bounded context and avoid adding this diagnostic loop to every production startup.

Also inspect resources supplied through explicit `resource.Merge` calls and `WithSchemaURL` options. Built-in detection can contribute a schema URL: for example, the SDK metadata detector constructs its result using the semantic-conventions package selected in that SDK's source. [Built-in detectors](https://github.com/open-telemetry/opentelemetry-go/blob/main/sdk/resource/builtin.go).

## Inspect what the build actually selected

From the application module, capture dependency information:

```bash
go list -m all
go mod graph
go list -deps ./...
```

Find the selected SDK and detector modules, then examine their resource constructors and semantic-conventions imports at those exact versions. The dependency package list helps reveal multiple `semconv/v1.*` import paths. Those paths can coexist in one build; updating a module does not automatically rewrite an application's older import path. Review any `replace` directives too. [Go module selection and graph commands](https://go.dev/ref/mod), [package listing](https://pkg.go.dev/cmd/go#hdr-List_packages_or_modules).

## Repair the inputs and verify the result

Prefer a compatible combination of SDK, detector implementations, and application resource construction. For a custom detector, make its emitted attributes conform to the schema it declares. For an external detector, check its release notes and source before upgrading or choosing another supported release. Removing an unnecessary detector is also an option when its metadata is genuinely unused.

Do not silence the conflict by copying all attributes into a schemaless resource or assigning the newest URL indiscriminately. That can hide incompatible names without correcting them. `NewSchemaless` is useful for attributes that intentionally have no declared schema, such as application-specific metadata; it is not a schema migration function. [Resource construction implementation](https://github.com/open-telemetry/opentelemetry-go/blob/main/sdk/resource/resource.go).

After the repair, run the exact production resource-construction path and require the schema-conflict error to disappear. Check critical attributes such as `service.name`, `host.name`, and deployment identity before passing the result to providers. Then inspect one exported telemetry item. A successful isolated detector check does not prove the final combination is correct, and a successful combination does not prove a downstream processor preserves its attributes.
