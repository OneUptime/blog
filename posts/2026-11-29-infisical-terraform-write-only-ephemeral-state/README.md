# How to Use Infisical `value_wo` and Ephemeral Terraform Resources Without Writing Secrets to State

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Infisical, Terraform, Security, Secrets Management

Description: Keep Infisical secret values out of Terraform plans and state with ephemeral inputs, ephemeral secret reads, write-only destinations, and explicit rotation revisions.

Terraform can hide a password in terminal output while still saving it in state. Keeping the password out of state requires a complete path: a source that does not persist the value, followed by a destination that accepts it without persisting it.

For Infisical, that means using an ephemeral input or an `ephemeral "infisical_secret"` read, then passing the result to a provider configuration or a supported write-only argument. When Terraform manages the destination secret in Infisical, that argument is `value_wo`.

## Choose versions and understand the boundary

Terraform introduced ephemeral variables and resources in 1.10. Write-only resource arguments require 1.11 or later. The examples below use Terraform 1.11.4 and pin the Infisical provider to 0.20.24; the version constraint permits newer Terraform 1.x releases. See HashiCorp's [sensitive-data requirements](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) and the [Infisical provider release](https://github.com/Infisical/terraform-provider-infisical/releases/tag/v0.20.24).

These constructs do different jobs:

| Construct | What happens to the secret value |
| --- | --- |
| Ordinary variable with `sensitive = true` | Redacted in normal output; can still be saved in plans and state |
| Variable with `ephemeral = true` | Omitted from plans and state; its consumers must permit ephemeral values |
| `ephemeral "infisical_secret"` | Reads an existing secret for the current operation without storing the result in Terraform artifacts |
| Managed `infisical_secret.value` | Stores the value in resource state, despite being marked sensitive |
| Managed `infisical_secret.value_wo` | Sends the value to Infisical without retaining that argument in plans or state |

Infisical still stores the destination secret. Ephemeral handling concerns Terraform's persistence; it does not make an Infisical secret temporary or delete it after the run. This provider's ephemeral resource reads an existing shared secret rather than creating a lease or generating a password.

## Configure the provider without persisting its credential

Use an existing machine identity and an access token obtained through your approved authentication workflow. Its permissions must cover the environments and folders used below. The write example needs permission to create and update the destination secret and describe it during refresh. The read example additionally needs permission to read the source value. Existing project, environment, and folder setup is a prerequisite.

Put the following shared configuration in `main.tf`:

```hcl
terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    infisical = {
      source  = "infisical/infisical"
      version = "0.20.24"
    }
  }
}

variable "infisical_host" {
  type    = string
  default = "https://app.infisical.com"
}

variable "infisical_token" {
  type      = string
  sensitive = true
  ephemeral = true
}

variable "project_id" {
  type = string
}

variable "secret_revision" {
  type    = number
  default = 1

  validation {
    condition     = var.secret_revision >= 1 && floor(var.secret_revision) == var.secret_revision
    error_message = "secret_revision must be a positive integer."
  }
}

provider "infisical" {
  host = var.infisical_host
  auth = {
    token = var.infisical_token
  }
}
```

The provider uses an `auth` object, with `token` inside it. These are the [provider's documented authentication fields](https://raw.githubusercontent.com/Infisical/terraform-provider-infisical/3c0fd102e17a89f4a5a9f4b453ca98cf0562520f/docs/index.md). Supply `TF_VAR_infisical_token` through your runner's protected environment. Set `TF_VAR_project_id` to the project ID, and override `TF_VAR_infisical_host` for your Infisical deployment. Do not put the token in HCL, command-line arguments, or a checked-in variable file.

## Write an ephemeral input to Infisical

Add this configuration to `main.tf`. Create `/apps/billing` in the project's `dev` environment first, and use a new destination secret name for this initial example:

```hcl
variable "app_secret" {
  type      = string
  sensitive = true
  ephemeral = true
}

resource "infisical_secret" "billing" {
  workspace_id = var.project_id
  env_slug     = "dev"
  folder_path  = "/apps/billing"
  name         = "BILLING_TOKEN"

  value_wo         = var.app_secret
  value_wo_version = var.secret_revision
}
```

Supply `TF_VAR_app_secret` from your secret injection mechanism. Both the authentication token and this value are ephemeral inputs. Using a regular input here could still put that input in the saved plan, even though the resource's `value_wo` field itself is write-only.

The [resource schema](https://raw.githubusercontent.com/Infisical/terraform-provider-infisical/3c0fd102e17a89f4a5a9f4b453ca98cf0562520f/docs/resources/secret.md) requires `value_wo_version` alongside `value_wo`. Do not also configure `value`; those arguments conflict.

With the protected environment populated, run:

```bash
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```

Commit the generated dependency lock file with your Terraform configuration. Review the plan before applying it. Supply the ephemeral inputs again in the apply process: Terraform deliberately does not recover them from `tfplan`. A fresh authentication token is fine, but keep the intended application secret consistent across the reviewed plan and apply. The plan cannot show a secret-value diff for a write-only field.

## Read an existing secret ephemerally

For a source already stored in Infisical, replace the preceding `app_secret` variable and `billing` resource with the following blocks. Keep the shared provider configuration and `secret_revision` variable. This example copies `BILLING_TOKEN` from `/shared` to `/apps/billing` in the same project's `dev` environment. Create the source with a nonempty literal value; secret-reference expansion is outside this example. If you already applied the input example, increase `secret_revision` before planning and applying this replacement so the provider actually publishes the source value. A fresh deployment can start at revision `1`:

```hcl
ephemeral "infisical_secret" "source" {
  workspace_id = var.project_id
  env_slug     = "dev"
  folder_path  = "/shared"
  name         = "BILLING_TOKEN"
}

resource "infisical_secret" "billing" {
  workspace_id = var.project_id
  env_slug     = "dev"
  folder_path  = "/apps/billing"
  name         = "BILLING_TOKEN"

  value_wo         = ephemeral.infisical_secret.source.value
  value_wo_version = var.secret_revision
}
```

The [ephemeral resource schema](https://raw.githubusercontent.com/Infisical/terraform-provider-infisical/3c0fd102e17a89f4a5a9f4b453ca98cf0562520f/docs/ephemeral-resources/secret.md) uses `workspace_id`, `env_slug`, `folder_path`, and `name`. It returns the secret through `.value`. Here, the source read and the destination value both avoid persistence in Terraform.

Use this copy only when you intend to manage two independently stored secrets. It is an explicit Terraform deployment operation, not a continuous Infisical sync. An ephemeral read can run during planning and again during apply, so source rotation between those operations can change the value delivered. Coordinate rotation with the deployment, or generate a fresh plan when the source changes.

An ephemeral result can also configure another provider's authentication fields. It cannot be assigned to an ordinary stored argument such as `infisical_secret.value`, a regular Kubernetes Secret `data` field, or a root-module output. Marking that output sensitive does not make it valid. HashiCorp documents the [allowed ephemeral contexts](https://developer.hashicorp.com/terraform/language/block/ephemeral).

## Make rotation an explicit revision change

For the first deployment, `secret_revision` is `1`. When you intend to publish a new value, provide the new input or update the Infisical source, then increase `TF_VAR_secret_revision` to `2` and run a fresh plan and apply.

Changing only the secret bytes does not schedule a write-only update. Terraform has no previous bytes to compare. In provider 0.20.24, the [update implementation](https://raw.githubusercontent.com/Infisical/terraform-provider-infisical/3c0fd102e17a89f4a5a9f4b453ca98cf0562520f/internal/provider/resource/secret_resource.go) sends a new value when the revision changes, rejects decreases, and preserves the value during other updates when the revision stays the same. Keep the revision increasing; to restore an earlier secret value, publish it under a new, higher revision.

The revision is ordinary state data. It is your deployment counter, not automatically the Infisical secret's version. In particular, `ephemeral.infisical_secret.source.version` is itself ephemeral and cannot be assigned to the stored `value_wo_version` argument. Use a reviewed, nonsecret counter rather than deriving the counter from the secret bytes.

A write-only refresh retrieves the destination's metadata without requesting its value in this pinned provider. It therefore cannot compare secret-value drift. If someone changes the destination directly, decide whether to accept that change or deliberately publish your intended value with a higher revision.

## Check the schema and resulting state

After initialization, check the installed provider rather than assuming an argument ending in `_wo` has the required behavior:

```bash
terraform providers schema -json | jq -e '
  .provider_schemas["registry.terraform.io/infisical/infisical"]
  .resource_schemas.infisical_secret.block.attributes.value_wo.write_only == true
'
```

After applying either example, this check prints only a boolean for the destination's value fields. Run it in a trusted environment without shell tracing or debug logging:

```bash
terraform show -json | jq -e '
  [.values.root_module.resources[]?
   | select(.address == "infisical_secret.billing")
   | (.values.value == null and .values.value_wo == null)]
  | length == 1 and all
'
```

The secret name, folder, project ID, metadata, and revision can still appear in state. Do not store credentials in those fields. This check covers the named resource only: inspect the whole configuration for ordinary secret data sources, outputs, files, or other resources that might persist the same value. A regular `random_password` resource or secret data source remains a persistence point even if its result eventually reaches `value_wo`.

For an existing secret, provider 0.20.24 supports a `write-only:` import prefix, documented in its resource schema. Use that mode when adopting a previously unmanaged secret; a plain import stores the secret under `value`. Write-only import initializes the revision to `1`. Switching an already managed resource from `value` to `value_wo` does not erase older state versions, plans, backups, or logs. Plan that migration separately, including historical artifact handling and rotation where necessary.

The examples were checked with the pinned native provider and Terraform CLI using synthetic values; no live Infisical deployment was changed. Terraform artifact omission does not protect a value printed by a script or captured by a provider debug log. Keep logging controlled, retain normal state access protections, and preserve the ephemeral-to-write-only path whenever you extend the configuration.
