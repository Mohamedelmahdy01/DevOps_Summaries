# Terraform CLI Module - Detailed Explanation

## 1. What the Terraform CLI is

The Terraform command-line interface (CLI) is the primary way to interact with Terraform.

- It provides the same command structure across AWS, Azure, GCP, on-premises infrastructure, SaaS services, Linux, macOS, and Windows.
- A command uses this pattern:

  ```text
  terraform <subcommand> <options/flags>
  ```

- Example:

  ```text
  terraform plan -out=plan-file
  ```

  - `terraform` invokes the CLI.
  - `plan` generates an execution plan.
  - `-out=plan-file` saves the plan for later use.

Once this structure is understood, Terraform commands are consistent and relatively easy to remember.

## 2. The Terraform workflow and CLI commands

### A. Write

Write infrastructure in HCL using `.tf` files.

Common writing and validation helpers:

- `terraform fmt` - formats configuration using Terraform's standard style.
- `terraform validate` - checks whether configuration is syntactically and structurally valid.
- `terraform -help` or `terraform <subcommand> -help` - displays built-in help.

Best practice: format and validate before planning or applying.

### B. Initialize

```bash
terraform init
```

Initialization:

- Downloads required provider plugins.
- Initializes the selected backend for state storage.
- Creates or updates the `.terraform` directory.
- Creates or updates `.terraform.lock.hcl`.
- Performs initial setup required before a plan or apply.

Think of `terraform init` as preparing the project and installing the tools Terraform needs.

Run `terraform init` when:

- Starting a new Terraform project.
- Adding or changing providers.
- Changing backend configuration.
- Provider or module dependencies need to be downloaded or refreshed.

### C. Plan

```bash
terraform plan
```

Planning does not make infrastructure changes. It compares:

- Desired configuration.
- Current state.
- Real-world infrastructure, including provider data or refresh behavior.

The plan identifies whether resources will be:

- Added: `+`
- Changed: `~`
- Destroyed: `-`
- Destroyed and recreated: `-/+`

Good practice: always review the plan before applying.

Save a plan to a file:

```bash
terraform plan -out=plan-file
```

The saved plan can be applied as a specific, reviewed execution plan.

Useful plan concepts shown in the module:

- `-destroy` can preview destruction behavior.
- `-refresh-only` or `-refresh=false` can control refresh behavior.
- `-replace=<address>` replaces a resource.
- `-target=<address>` limits operations to a resource or module.
- `-var name=value` sets a variable on the command line.
- `-input=false` disables interactive input.
- `-no-color` removes terminal color codes.

Do not assume `-target` is for normal project usage; it is mainly for exceptional troubleshooting and does not replace a complete, normal apply.

### D. Apply

```bash
terraform apply
```

Apply:

- Generates a plan, refreshes state, and asks for confirmation unless otherwise configured.
- Creates, updates, or removes infrastructure according to configuration.
- Updates the state file with the new resource information.
- Prints configured output values after completion.

Terraform normally asks for exactly `yes` before it applies.

For automation or a pipeline:

```bash
terraform apply -auto-approve
```

This skips the confirmation prompt. Use it only when the automation and plan are carefully controlled.

To apply a previously saved plan:

```bash
terraform apply plan-file
```

### E. Destroy

```bash
terraform destroy
```

Destroy removes all resources that Terraform currently manages in the configuration/state scope.

Important points:

- It normally creates a destruction plan and asks for confirmation.
- It removes managed resources and updates state.
- It is not the same as deleting or changing only one `.tf` file; Terraform destroy is broad.
- Use `-auto-approve` to skip confirmation, but use this flag very carefully.

For automation:

```bash
terraform destroy -auto-approve
```

Before destroying, verify the working directory, workspace, backend, state, and plan.

## 3. Resource changes and replacement

When a resource changes, Terraform may be able to update it directly. Otherwise, the provider may require replacement.

Replacement behavior depends on the provider and resource schema.

Example:

```hcl
resource "random_pet" "name" {
  length = 3
}
```

Changing `length` from 2 to 3 may force the provider to replace the resource. The plan can show:

- One resource changed or replaced.
- One old resource destroyed.
- One new resource created.

`-/+` means destroy and recreate. Terraform will only know whether replacement is necessary based on provider behavior and resource configuration.

## 4. State commands

State records Terraform-managed resources and their real-world identities.

Common commands:

```bash
terraform state list
terraform state show <resource-address>
terraform show
```

- `terraform state list` lists resources in state.
- `terraform state show <address>` displays detailed state for one resource.
- `terraform show` displays information about the managed infrastructure and state or saved plan.

Additional state operations exist for renaming, moving, removing, or importing resources. They are sensitive operations and should be reviewed carefully before use.

## 5. Additional important subcommands

| Command | Purpose |
|---|---|
| `terraform fmt` | Formats `.tf` files consistently |
| `terraform validate` | Checks configuration correctness |
| `terraform init` | Initializes the directory and dependencies |
| `terraform plan` | Previews configuration changes |
| `terraform apply` | Applies configuration changes |
| `terraform destroy` | Removes managed infrastructure |
| `terraform state` | Inspects or manages state entries |
| `terraform show` | Shows state or plan information |
| `terraform import` | Associates existing infrastructure with Terraform state |
| `terraform version` | Displays the Terraform CLI and platform version |

Other commands exist beyond this introductory set, but these form the main Terraform workflow and exam-focused baseline.

Deprecated commands such as `taint` and `untaint` may still appear in some CLI help output, but current documentation should be used as the source of truth. Their replacement or equivalent behavior is commonly handled through resource addressing and `-replace`.

## 6. Formatting details

```bash
terraform fmt
```

By default, `terraform fmt` reformats `.tf` files in the current working directory. It does not normally recurse through subdirectories.

To format the current directory and all subdirectories:

```bash
terraform fmt -recursive
```

Formatting is non-destructive in the sense that it changes presentation, not infrastructure. However, it does modify source files and should be included in normal development workflows.

## 7. CLI help and autocomplete

### Autocomplete

Enable shell completion with:

```bash
terraform -install-autocomplete
```

Then reload or restart the shell as required. Press **Tab** to complete subcommands and options.

Autocomplete reduces typing and helps discover valid commands.

### General help

```bash
terraform help
terraform -help
terraform --help
```

These display available commands and global options.

### Subcommand help

```bash
terraform plan -help
terraform plan --help
terraform validate -help
```

Subcommand help shows available options, syntax, and command-specific behavior.

The official documentation at `developer.hashicorp.com/terraform` provides deeper tutorials and reference material.

## 8. Environment variables

Environment variables allow Terraform behavior or values to be configured without hardcoding sensitive values in `.tf` files.

### Terraform log level

```bash
TF_LOG=DEBUG
```

`TF_LOG` enables Terraform diagnostic logging. It is useful for troubleshooting provider or CLI behavior.

Log values may include `TRACE`, `DEBUG`, `INFO`, `WARN`, or `ERROR`, depending on the current Terraform logging levels.

### Terraform variables

Terraform variables are usually assigned in this priority pattern:

1. Default value in the variable block.
2. `.tfvars` or automatic variable files.
3. `-var` or `-var-file`.
4. `TF_VAR_<name>` environment variables.
5. Interactive prompt, where applicable.

For a variable declared as:

```hcl
variable "server_name" {
  type = string
}
```

Set it on Linux or macOS:

```bash
export TF_VAR_server_name="web-server"
```

Set it in PowerShell:

```powershell
$env:TF_VAR_server_name = "web-server"
```

Terraform reads the environment variable and supplies it to `var.server_name`.

Example variable definition:

```hcl
variable "number_of_pets" {
  type        = number
  description = "How many pets to generate"
}

resource "random_pet" "name" {
  length = var.number_of_pets
}
```

Then:

```bash
export TF_VAR_number_of_pets=3
terraform plan
```

If no value is provided, Terraform may prompt for a required variable.

### Provider and service credentials

Terraform providers often read credentials from environment variables rather than configuration files.

AWS examples:

```bash
export AWS_ACCESS_KEY_ID="<access-key>"
export AWS_SECRET_ACCESS_KEY="<secret-key>"
export AWS_REGION="us-east-1"
```

Vault example:

```bash
export VAULT_TOKEN="<token>"
```

Azure, GCP, Kubernetes, SaaS platforms, and other providers may use provider-specific environment variables.

Best practices:

- Do not commit credentials to `.tf` files or source control.
- Use environment variables, secret managers, workload identity, or CI/CD secret stores.
- Avoid displaying real secret values in logs or screenshots.
- Use the principle of least privilege.

## 9. Demo workflow recap

A complete basic CLI demonstration follows this sequence:

```bash
terraform version
terraform fmt
terraform init
terraform validate
terraform plan
terraform plan -out=plan-file
terraform apply
terraform state list
terraform destroy
```

Example demo:

1. Create `main.tf`.
2. Add the `random` provider.
3. Add a `random_pet` resource.
4. Add an output block.
5. Run `terraform fmt`.
6. Run `terraform init` to download the provider and initialize state.
7. Run `terraform validate`.
8. Run `terraform plan`.
9. Optionally save the plan with `-out`.
10. Run `terraform apply`; review and confirm.
11. Inspect resources with `terraform state list` or `terraform show`.
12. Modify configuration and create another plan.
13. Review replacement/destroy behavior.
14. Run `terraform destroy` when cleanup is required.

## 10. Exam-focused concepts

Remember these distinctions:

- `terraform init` prepares the working directory and downloads providers/modules.
- `terraform validate` checks syntax and configuration validity.
- `terraform fmt` formats source files.
- `terraform plan` previews changes and makes no infrastructure changes.
- `terraform apply` performs the planned changes and updates state.
- `terraform destroy` removes resources tracked in state.
- `-auto-approve` bypasses apply/destroy confirmation.
- `-out=<file>` saves a plan.
- `TF_VAR_<name>` sets a Terraform input variable through the environment.
- `TF_LOG` controls Terraform logging.
- `terraform state list` displays managed resource addresses.
- `terraform show` displays state or plan details.
- `terraform import` brings existing infrastructure under Terraform management.
- Provider credentials should not be stored in Terraform source files.
- Environment variables are useful for credentials and dynamic configuration.

## 11. Safe operating checklist

Before `apply` or `destroy`:

1. Confirm the current directory.
2. Confirm the selected workspace.
3. Confirm the backend and state file.
4. Run `terraform validate`.
5. Run `terraform plan`.
6. Review additions, changes, replacements, and destructions.
7. Confirm credentials and target environment.
8. Use `-out` and apply the saved plan when approval separation is required.
9. Avoid `-auto-approve` for manual destructive operations.
10. Verify the result with `terraform show` or `terraform state list`.
