# 40 - Terraform File Structure and Organization

## Purpose of this lesson

This lesson explains how to organize Terraform code as a project grows:

- How `.tf` files and Terraform blocks fit together.
- How multiple files in one working directory are processed.
- Which file names are conventional and which files Terraform creates.
- How subdirectories separate projects and environments.
- How this structure reduces risk and prepares a project for reusable modules.

## 1. A Terraform working directory

A Terraform working directory is the directory where you run Terraform commands such as:

- `terraform init`
- `terraform plan`
- `terraform apply`
- `terraform destroy`

At first, a small configuration can live in one file:

```hcl
# main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"
}
```

Terraform configuration is made from blocks such as:

- `terraform` blocks
- `provider` blocks
- `resource` blocks
- `data` blocks
- `variable` blocks
- `output` blocks
- `module` blocks

Each block describes some part of the desired infrastructure or how Terraform should interact with providers and data.

## 2. The `.tf` file extension

Terraform configuration files normally use the `.tf` extension.

For example:

- `main.tf`
- `variables.tf`
- `outputs.tf`
- `providers.tf`

When a Terraform command is run, Terraform loads the relevant configuration files from the current directory and combines their declarations into one configuration. The files do not form isolated programs. Resources and blocks can reference declarations from other files in the same directory.

Example:

```hcl
# variables.tf
variable "region" {
  type    = string
  default = "us-east-1"
}
```

```hcl
# providers.tf
provider "aws" {
  region = var.region
}
```

Both files work together even though the variable and provider are declared separately.

## 3. Why split configuration into multiple files

As infrastructure grows, placing every variable, provider, resource, and output in one file becomes difficult to read and maintain.

Splitting a configuration improves:

- **Readability:** A reader can open files by purpose.
- **Maintainability:** Changes are easier to locate.
- **Collaboration:** Teams can change smaller, more focused sections.
- **Reusability:** Logical groups can later become modules.
- **Review quality:** Pull requests reveal the area that changed.

It does not create separate Terraform states or separate deployments. It simply organizes code within one root module.

## 4. Terraform combines files in the working directory

When Terraform is run in a directory, it processes the `.tf` configuration files in that directory as one configuration.

Important details:

- Terraform loads the root module directory; it does not recursively load every subdirectory.
- Terraform joins declarations from all relevant `.tf` files.
- Resource references can cross file boundaries.
- Terraform determines dependencies through references and builds a dependency graph.
- A subdirectory containing Terraform code is a separate working directory unless it is intentionally invoked or included by a module.

For example, `network.tf`, `kubernetes.tf`, and `main.tf` can be different files, but Terraform sees their declarations together.

## 5. Common file organization

Terraform does not require a universal set of names. These names are conventions adopted by the community:

| File | Typical purpose |
|---|---|
| `main.tf` | Primary infrastructure resources and core configuration |
| `variables.tf` | Input variable declarations |
| `outputs.tf` | Output value declarations |
| `providers.tf` | Provider requirements and provider configurations |
| `terraform.tfvars` | Values for input variables |
| `versions.tf` | Terraform and provider version constraints |
| `locals.tf` | Local value declarations |
| `data.tf` | Data-source declarations |

The conventional names improve consistency, but Terraform's behavior depends on file purpose and content, not just the filename.

## 6. `main.tf`

`main.tf` commonly contains the main resources and their configurations.

Examples of blocks that may be placed here:

- Network resources
- Compute resources
- Databases
- Kubernetes resources
- Module calls
- Core application infrastructure

The name is conventional. A resource does not have to be in `main.tf`; it can be in `network.tf`, `compute.tf`, or another `.tf` file.

## 7. `variables.tf`

`variables.tf` normally contains input variable declarations.

```hcl
variable "instance_type" {
  type        = string
  description = "EC2 instance type"
  default     = "t3.micro"
}
```

The file does not assign a value for every variable. It describes:

- The variable name
- The expected type
- A description
- Optional validation rules
- Whether a default value exists

## 8. `outputs.tf`

`outputs.tf` normally contains output declarations.

```hcl
output "instance_public_ip" {
  description = "Public IP address of the instance"
  value       = aws_instance.example.public_ip
}
```

Outputs can:

- Display values after `terraform apply`
- Return values to users
- Feed values into automation
- Expose values to a parent module

## 9. `providers.tf`

`providers.tf` commonly contains provider configuration.

```hcl
provider "aws" {
  region = var.region
}
```

It may also contain:

- Provider aliases
- Regional or account-specific provider settings
- Provider configuration used by module calls

Provider requirements can instead be kept in `versions.tf` or a `terraform` block.

## 10. `terraform.tfvars`

`terraform.tfvars` is the conventional file for variable assignments.

```hcl
region        = "us-east-1"
instance_type = "t3.small"
```

Important distinction:

- `variables.tf` declares a variable.
- `terraform.tfvars` assigns a value to that variable.
- The extension is `.tfvars`, not `.tf`.

Terraform automatically loads `terraform.tfvars` and files ending in `.auto.tfvars`. Other variable files can be selected explicitly with `-var-file`.

For example:

```powershell
terraform apply -var-file="prod.tfvars"
```

## 11. Files managed by Terraform

Terraform can create and update operational files automatically.

### `terraform.tfstate`

The primary state file is `terraform.tfstate` by default.

It records information Terraform uses to connect configuration declarations to real infrastructure.

State contains:

- Resource addresses
- Resource IDs
- Resource attributes
- Metadata and dependencies
- Some provider and module information

State is important because Terraform uses it to determine whether infrastructure must be created, changed, or destroyed.

State may contain sensitive values. It should normally be protected and should be stored in a secure remote backend for team environments.

### `terraform.tfstate.backup`

This file is a backup copy of a previous state. Terraform creates or updates it when state changes.

Its purpose is recovery after an unexpected state change or corruption.

The backup file should not be treated as a replacement for a tested state-management and disaster-recovery procedure.

### Dependency lock file

The standard dependency lock file name is `.terraform.lock.hcl`.

It records provider package selections and checksums. Terraform uses it to keep provider versions consistent across runs and environments.

The lesson transcript refers to a "terraform.lock file," but the correct modern standard name begins with a dot:

```text
.terraform.lock.hcl
```

It is normally committed to version control so team members and CI/CD systems use the same provider selections.

### `.terraform/` directory

After initialization, Terraform may create a `.terraform/` directory containing provider plugins and modules downloaded for the working directory.

This directory is normally ignored by Git. It can be rebuilt by running `terraform init`.

## 12. `.gitignore`

A `.gitignore` file tells Git which files to exclude from version control.

A typical Terraform `.gitignore` should exclude:

```text
.terraform/
*.tfstate
*.tfstate.*
crash.log
crash.*.log
*.tfvars
!example.tfvars
```

The exact ignore policy depends on the organization. Variable files may contain secrets and should be excluded unless they contain only harmless example values.

Never assume that `.gitignore` prevents exposure if sensitive values were committed before the ignore rule was added.

## 13. Files that should usually be committed

Usually commit:

- `.tf` configuration files
- `.tfvars` files that contain no secrets
- `.terraform.lock.hcl`
- `.gitignore`
- `README.md`

Usually do not commit:

- `.terraform/`
- Local `terraform.tfstate`
- `terraform.tfstate.backup`
- Secret variable files
- Local CLI or environment-specific files

Best practice is to use remote state, state locking, and environment-specific variable files or secrets services.

## 14. Organizing projects and environments with subdirectories

Terraform should not place unrelated infrastructure projects in the same working directory if they should have separate lifecycles.

A common layout is:

```text
terraform/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── outputs.tf
│   ├── test/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── outputs.tf
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       └── outputs.tf
└── modules/
    ├── network/
    └── application/
```

Alternative layouts can split by project rather than environment:

```text
terraform/
├── network/
├── kubernetes/
├── vault/
├── github/
└── applications/
```

## 15. Benefits of subdirectories

### Independent working directories

Each subdirectory that contains Terraform configuration has its own root module and can have its own state.

Running `terraform apply` in `dev/` does not directly apply `prod/`.

### Reduced blast radius

A bad change or accidental apply in development is less likely to affect production.

This is the meaning of **blast radius**: the number of resources or environments that can be affected by a change or failure.

### Environment isolation

Development, test, and production can use:

- Different state files
- Different provider accounts or credentials
- Different sizes or counts
- Different variable values
- Different approval workflows

### Modular infrastructure

The structure creates a natural path toward reusable modules:

- A network module
- A Kubernetes module
- An application module
- A database module

## 16. State isolation

Each working directory normally manages separate state. It is also possible for multiple directories to manage the same remote state incorrectly, but that requires explicit misconfiguration or backend use.

Good practice:

- One state scope per independently managed infrastructure unit
- Remote state storage for teams
- State locking to prevent concurrent modifications
- Least-privilege access to state
- Encryption for state at rest and in transit
- Strict access to backups and secrets

Never copy a local state file between environments as a shortcut.

## 17. Subdirectories are not loaded recursively

This is a common exam and practical misunderstanding.

If you run Terraform in this directory:

```text
project/
├── main.tf
└── environments/
    └── dev/
        └── main.tf
```

Terraform in `project/` loads `main.tf` at the top level but does not automatically process `environments/dev/main.tf`.

To manage that environment, change into `project/environments/dev/` and run Terraform there, or call it from configuration with a module.

## 18. Modules compared with file organization

Splitting files in the same directory is organizational; it creates only one configuration.

Splitting work into modules creates reusable components.

Example:

```hcl
module "network" {
  source = "./modules/network"

  cidr = "10.0.0.0/16"
}
```

The module can contain its own:

- `main.tf`
- `variables.tf`
- `outputs.tf`

The root module passes inputs to the child module and receives outputs back.

## 19. Resource references across files

One Terraform file can reference an output or declared value from another file.

Example:

```hcl
# variables.tf
variable "instance_name" {
  type = string
}

# main.tf
resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t3.micro"

  tags = {
    Name = var.instance_name
  }
}
```

There is no need to import declarations between `.tf` files. Terraform combines them as a single configuration.

## 20. Terraform file processing order

Terraform does not execute files one after another as ordinary scripts.

Instead, it:

1. Parses all relevant configuration files.
2. Builds declarations and references.
3. Creates a dependency graph.
4. Determines the required order of operations.
5. Plans resource changes.
6. Applies operations according to dependencies.

Therefore, file order should not be used to control resource creation. Use resource references and Terraform dependencies to express order.

## 21. Recommended repository structure

A simple and maintainable structure for one project could be:

```text
project/
├── .gitignore
├── README.md
├── main.tf
├── providers.tf
├── variables.tf
├── terraform.tfvars
├── outputs.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

A larger organization may use:

```text
terraform/
├── live/
│   ├── dev/
│   ├── test/
│   └── prod/
└── modules/
    ├── network/
    ├── compute/
    └── database/
```

The live directories contain deployed environments, while modules contain reusable component implementations.

## 22. Practical review checklist

Use this checklist before reviewing or accepting Terraform changes:

- Are configuration files placed in the correct working directory?
- Are names conventional and easy to understand?
- Are variables declared in `variables.tf`?
- Are values separated from declarations?
- Are outputs in `outputs.tf`?
- Are provider settings clear and consistent?
- Is the `.terraform.lock.hcl` reviewed when providers change?
- Is state kept out of version control or managed by a secure remote backend?
- Are secrets excluded from `.tfvars` and Git?
- Is state separated for dev, test, and production?
- Does a subdirectory represent an independent deployment?
- Are resource references used instead of relying on file order?
- Will the change affect only the intended environment?
- Are reusable parts prepared or moved into modules?

## 23. Common misconceptions

### "Terraform requires `main.tf`"

Terraform does not require `main.tf`. It looks for configuration in the working directory based on file extensions and configuration conventions. `main.tf` is widely used because it is clear.

### "Terraform executes files alphabetically"

Terraform does not execute root configuration files as scripts in alphabetical order. It parses them together and uses dependency relationships.

### "A subdirectory is automatically included"

Terraform does not recursively execute all nested folders. A subdirectory must be used as a separate working directory or called with a module.

### "Multiple files create multiple states"

Multiple files in one working directory create one combined configuration and generally one state for that root module.

### "The lock file stores infrastructure state"

The lock file is for provider dependency consistency. Infrastructure state is stored in `terraform.tfstate` or in a remote backend.

### "`terraform.tfvars` is required"

Terraform can run with variable defaults or values supplied through CLI options, environment variables, or other variable files. `terraform.tfvars` is conventional but not mandatory.

## 24. Certification review points

For the HashiCorp Terraform Associate exam, remember:

- Terraform configuration files use `.tf`.
- Terraform loads relevant files in the current working directory and combines them.
- Terraform does not require the community file names, but the names are standard conventions.
- `variables.tf`, `outputs.tf`, `providers.tf`, and `main.tf` are organization conventions.
- `terraform.tfvars` is a variable-values file and is automatically loaded.
- Terraform automatically creates and manages state.
- The standard dependency lock file is `.terraform.lock.hcl`.
- State files and other generated/local data should generally be excluded from Git.
- Subdirectories can isolate projects and environments.
- Separate working directories can have separate state.
- Subdirectories are not recursively loaded unless configured as modules or run separately.
- Good organization reduces blast radius and makes infrastructure easier to maintain.

## 25. Short lesson summary

Terraform code can begin in a single file, but a growing project should be divided into clear, purposeful files and directories.

Files such as `main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`, and `terraform.tfvars` make configuration easier to navigate. Terraform combines `.tf` files in the same working directory and uses references to build dependencies.

Terraform also manages operational files, especially state and provider dependency locks. Secure state and a correct `.gitignore` are essential for safe collaboration.

For larger environments, separate subdirectories create independent working directories. This isolates development, test, and production, reduces blast radius, and prepares the project for reusable modules.
