# Core Terraform Workflow: Study Guide

## 1. What Terraform Is

Terraform is Infrastructure as Code. It uses configuration files to describe a desired infrastructure state rather than a list of step-by-step commands.

Terraform determines how to create, update, or remove resources and handles dependencies automatically.

### Practical workflow

```text
Write -> Init -> Validate -> Plan -> Apply
```

### HashiCorp core workflow

```text
Write -> Plan -> Apply
```

`terraform init` is an additional setup step required before planning or applying.

---

## 2. Workflow stages

| Stage | Command | Purpose |
|---|---|---|
| Write | Edit `.tf` files | Describe the desired infrastructure |
| Initialize | `terraform init` | Download providers/modules and configure the backend |
| Validate | `terraform validate` | Check syntax and configuration structure |
| Plan | `terraform plan` | Preview create, update, and destroy actions |
| Apply | `terraform apply` | Execute the changes and update state |
| Destroy | `terraform destroy` | Remove resources managed by the current workspace |

---

## 3. Write

Terraform configuration is written in HCL and stored in `.tf` files.

Examples of resources:

- Virtual machines
- Networks and subnets
- Storage
- Load balancers
- Databases
- Kubernetes clusters
- Security rules

Terraform configurations describe the end state. They do not normally describe procedural operations.

Configurations are iterative:

1. Start with a small set of resources.
2. Add or modify resources.
3. Run the workflow again.
4. Refine infrastructure continuously.

---

## 4. Terraform Init

```shell
terraform init
```

Run `terraform init`:

- At the start of a new project.
- After adding or removing providers or modules.
- After upgrading providers or modules.
- After changing backend settings.
- To rebuild a corrupted or deleted `.terraform` directory.

### What Init does

- Initializes the working directory.
- Downloads required provider plugins.
- Downloads referenced modules.
- Configures where Terraform state is stored.
- Creates or updates `.terraform.lock.hcl`.
- Creates local provider/module caches.

Terraform init is the first command normally run after writing configuration.

---

## 5. Dependency lock file

Name:

```text
.terraform.lock.hcl
```

Purpose:

- Locks provider dependency versions.
- Improves consistency across machines and team members.
- Records the exact provider versions downloaded by init.
- Should be committed to version control.

Terraform manages this file automatically; do not edit it manually.

---

## 6. `.terraform` directory

The `.terraform` directory is created in the working directory.

Typical structure:

```text
.terraform/
├── providers/
└── modules/
```

### `.terraform/providers`

Contains downloaded provider binaries and cached provider files.

### `.terraform/modules`

Contains modules downloaded from registries or Git repositories.

Important details:

- This directory is Terraform-managed local cache.
- It should not be committed to Git.
- Add it to `.gitignore`.
- It may be deleted safely.
- Running `terraform init` recreates it.

---

## 7. Terraform Validate

```shell
terraform validate
```

Validate performs syntax and structural checks:

- Is the HCL valid?
- Are resource blocks structured correctly?
- Are required attributes present?
- Are references to variables/resources valid?

Validate does not:

- Connect to cloud provider APIs.
- Confirm that resource names or AMI IDs exist.
- Verify provider credentials or permissions.
- Guarantee that `apply` will succeed.

### Required init

Initialize first:

```shell
terraform init
terraform validate
```

Init downloads providers and makes provider schemas available to validate.

Running validate before init may fail and instruct you to initialize the working directory.

---

## 8. Terraform Plan

```shell
terraform plan
```

Terraform plan is a dry run. It does not create, modify, or destroy infrastructure.

It compares:

1. The Terraform configuration, or desired state.
2. The state file.
3. Current real-world resources managed by Terraform.

Plan refreshes provider state and shows the actions Terraform would perform.

### Plan symbols

| Symbol | Meaning |
|---|---|
| `+` | Create a resource |
| `~` | Update a resource in place |
| `-` | Destroy a resource |
| `-/+` or `+/-` | Destroy and recreate a resource |

Example summary:

```text
Plan: 2 to add, 1 to change, 2 to destroy.
```

If a resource must be replaced, the plan shows attributes marked `forces replacement`.

Plan is the first normal workflow command that interacts with provider APIs to inspect current state.

---

## 9. Saving a plan

Save a plan to a file:

```shell
terraform plan -out=myplan.tfplan
```

The `.tfplan` extension is conventional but not mandatory.

Apply the exact saved plan:

```shell
terraform apply myplan.tfplan
```

Applying a saved plan:

- Skips replanning.
- Executes the exact approved options.
- Does not prompt for approval in the saved-plan workflow described by this course.
- Is useful for pull request reviews and approval pipelines.

---

## 10. Resource graph

Terraform automatically builds a dependency graph from resource references.

### Implicit dependencies

An implicit dependency is created when one resource references another:

```hcl
resource "aws_subnet" "example" {
  vpc_id = aws_vpc.example.id
}
```

The VPC must be created before the subnet.

Terraform discovers this dependency automatically from the resource reference.

### Explicit dependencies

Use `depends_on` when Terraform cannot automatically detect a required order:

```hcl
depends_on = [aws_instance.database]
```

This explicitly tells Terraform:

```text
Create the database before creating this resource.
```

Key facts:

- Resource block order in files does not control execution order.
- Terraform uses the dependency graph.
- Implicit dependencies are preferred.
- `depends_on` is an explicit dependency exception.

---

## 11. Parallel execution

Terraform processes resources without dependencies at the same time.

The default parallel operation limit is `10`.

Change it using `-parallelism`:

```shell
terraform apply -parallelism=5
terraform plan -parallelism=5
terraform destroy -parallelism=5
```

Use a lower value when:

- A provider has API rate limits.
- You need to reduce infrastructure load.
- You are troubleshooting and want sequential behavior.

Setting `-parallelism=1` executes one operation at a time.

---

## 12. Terraform Apply

```shell
terraform apply
```

Apply is the execution stage:

- Runs a plan.
- Shows the proposed changes.
- Contacts provider APIs.
- Creates, modifies, or destroys resources.
- Updates state incrementally.

By default, apply asks for confirmation:

```text
Do you want to perform these actions?
Enter "yes" to continue.
```

### Apply with a saved plan

```shell
terraform apply myplan.tfplan
```

This executes the saved plan without replanning.

### Apply with auto approval

```shell
terraform apply -auto-approve
```

This skips the confirmation prompt.

For a non-interactive pipeline:

```shell
terraform apply -auto-approve -input=false
```

- `-auto-approve` skips approval.
- `-input=false` disables interactive prompts.

Avoid `-auto-approve` for manual production changes.

---

## 13. Apply behavior

### State locking

Terraform locks the state during apply operations.

This prevents two people or processes from modifying the same infrastructure concurrently and avoids state corruption.

The lock is released after completion or failure.

### Incremental state updates

Terraform updates state as resources are successfully created, updated, or destroyed.

If apply fails halfway through:

- Successful resources remain in state.
- Failed resources can be corrected.
- Apply can be rerun to continue remaining work.

### No automatic rollback

Terraform does not automatically destroy resources that succeeded earlier when a later resource fails.

AWS CloudFormation is an example of a tool that can have rollback behavior; Terraform does not provide that exact behavior by default.

After a partial failure, you must:

- Fix the issue and continue; or
- Explicitly destroy resources that should be removed.

---

## 14. Terraform Destroy

```shell
terraform destroy
```

Destroy removes resources managed by Terraform in the current workspace.

Behavior:

- It creates a destruction plan.
- It asks for confirmation.
- It only destroys resources known to Terraform and tracked in state.
- It does not destroy unrelated resources created outside Terraform or by another configuration.
- Resources are destroyed in reverse dependency order.

Example dependency order:

```text
Destroy VM first
Destroy subnet second
Destroy VPC last
```

Destroy is normally irreversible from Terraform's perspective. Provider-specific snapshots or backups may offer recovery, but Terraform itself does not provide an undo operation.

### Remove one resource

The preferred method is:

1. Remove or delete the resource block from the `.tf` file.
2. Run `terraform apply`.

Terraform detects that the resource is no longer in the desired state and destroys it.

### Target a resource

```shell
terraform destroy -target=aws_instance.web1
```

This destroys only the targeted resource.

Use targeted destroy carefully:

- If the resource block remains in configuration, the next apply recreates it.
- Targeting is an advanced operation and may be less safe than removing a resource block and running a normal apply.

---

## 15. Terraform state

State maps Terraform configuration to real-world resources.

It records provider-specific IDs such as:

- Instance IDs
- Cluster IDs
- Database IDs
- Network IDs

After a successful apply, state tracks the created infrastructure.

When a resource is destroyed:

- Terraform removes it from state.
- It no longer considers the resource managed.

---

## 16. Updates and replacements

### Update in place

Shown as `~`.

The provider supports changing the resource without recreating it.

Example:

```text
Name or tag change
```

### Replacement

Shown as `-/+` or `+/-`.

The provider does not support changing the attribute in place. Terraform must:

1. Destroy the old resource.
2. Create a new resource.

The plan identifies the attribute that `forces replacement`.

Always review replacements carefully before applying.

---

## 17. Apply best practices

Before apply:

1. Confirm the current directory.
2. Confirm the backend and workspace.
3. Run init when providers/modules change.
4. Run validate.
5. Run plan separately for a complex change.
6. Read the plan before typing `yes`.
7. Test in development or staging before production.
8. Watch for unexpected deletions or replacements.

After apply:

1. Verify that resources changed correctly in the provider console.
2. Check logs and resource status.
3. Commit configuration changes to version control.
4. Do not assume success because Terraform returned no errors.

Large resource provisioning may take several minutes. Terraform may be waiting for the provider platform to finish.

---

## 18. Most important exam facts

Memorize these points:

- `terraform init` initializes the working directory and downloads providers/modules.
- Init configures the backend.
- Init creates or updates `.terraform.lock.hcl`.
- Init creates the `.terraform` cache directory.
- `.terraform.lock.hcl` should be committed to version control.
- `.terraform` should be ignored with `.gitignore`.
- `terraform validate` checks syntax and structure offline.
- Validate does not connect to providers.
- Run `terraform init` before `terraform validate`.
- `terraform plan` is a dry run.
- Plan refreshes state and shows expected changes.
- `+` creates; `~` updates; `-` destroys; `-/+` replaces.
- `terraform plan -out=file` saves a plan.
- `terraform apply file` executes a saved plan.
- `terraform apply` runs a plan and prompts for confirmation.
- `terraform apply -auto-approve` skips confirmation.
- `-input=false` disables interactive prompts.
- Default parallelism is `10`.
- `-parallelism=N` controls parallel operations.
- Implicit dependencies come from resource references.
- Explicit dependencies use `depends_on`.
- Apply uses state locking.
- Apply updates state incrementally.
- Apply does not automatically roll back successful resources.
- Destroy removes only resources managed in state.
- Targeted destroy should be used carefully.
- Deleting a resource block and running apply is the preferred way to remove one resource.

---

## 19. Common command scenarios

### Preview changes

```shell
terraform plan
```

### Validate configuration

```shell
terraform init
terraform validate
```

### Create and later apply an approved plan

```shell
terraform plan -out=approved.tfplan
terraform apply approved.tfplan
```

### Remove one resource

Remove its resource block, then:

```shell
terraform apply
```

### Remove the entire managed infrastructure

```shell
terraform destroy
```

### Use Terraform in automation

```shell
terraform apply -auto-approve -input=false
```

### Reduce concurrent operations

```shell
terraform apply -parallelism=3
```

---

## 20. Final exam review order

For a Terraform workflow question, ask:

1. Is the goal to write, initialize, validate, plan, apply, or destroy?
2. Does init need to run first?
3. Is validate being used for syntax or provider deployment verification?
4. Is plan a preview or is apply an execution?
5. Is a saved plan involved?
6. Is the resource being updated or replaced?
7. Is there an implicit or explicit dependency?
8. Should one resource or all managed resources be removed?
9. Is the pipeline interactive or non-interactive?
