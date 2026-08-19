---
name: terragrunt-configuration
description: >
  Configure Terragrunt units and stacks using HCL files (terragrunt.hcl, terragrunt.stack.hcl).
  Covers remote_state, dependency, include, locals, generate, engine, and inputs blocks,
  built-in HCL functions, and stack generation. Triggers on: "write a terragrunt.hcl",
  "configure remote state backend", "set up dependency between units", "create a stack file",
  "add a generate block", "use include with a label", "pass inputs to Terraform".
  Does not trigger on: discovery or filter queries (use terragrunt-discovery-filter),
  strict controls or experiments (use terragrunt-strict-experiments),
  repository contributor tasks (use terragrunt-development).
---

# Terragrunt Configuration

## Activation

When this skill is active, output:

```
USING terragrunt-configuration SKILL — <current action>
```

When composed with the development companion:

```
USING terragrunt-development terragrunt-configuration SKILLS — <current action>
```

## Scope

Writing and validating Terragrunt HCL configuration files:

- `terragrunt.hcl` unit configuration files
- `terragrunt.stack.hcl` stack configuration files
- `terragrunt.values.hcl` values files for stacks

### Exclusions

- Discovery phases and filter query syntax → `terragrunt-discovery-filter`
- Strict controls and experiment registration → `terragrunt-strict-experiments`
- Repository code changes, CI, testing conventions → `terragrunt-development`
- Installing or running Terragrunt as an end user (see docs at `docs/src/content/docs/`)

## Inputs

- The HCL blocks and attributes the user wants to configure
- The directory structure and relationship between units
- The cloud provider backend (S3, GCS, etc.)

## Workflow

### 1. Identify the configuration type

Determine whether the user is working with a **unit** (`terragrunt.hcl`) or a **stack** (`terragrunt.stack.hcl`).

- Unit configs live in individual directories and define a single Terraform/OpenTofu module invocation.
- Stack configs define a collection of units and nested stacks with `unit` and `stack` blocks.
- Reference: `pkg/config/config.go:TerragruntConfig`, `pkg/config/stack.go:StackConfig`

### 2. Configure HCL blocks for units

The `terragrunt.hcl` file supports these top-level blocks and attributes:

| Block/Attribute | Purpose | Evidence |
|---|---|---|
| `remote_state` | Backend configuration for Terraform state | `pkg/config/config.go:MetadataRemoteState` |
| `dependency` | Declare a dependency on another unit's outputs | `pkg/config/dependency.go:Dependency` |
| `include` | Inherit configuration from a parent file (requires a label) | `pkg/config/include.go:IncludeConfig` |
| `locals` | Define local variables accessible in the same file | `pkg/config/locals.go` |
| `generate` | Generate files into the unit's working directory | `pkg/config/config.go:MetadataGenerateConfigs` |
| `terraform` | Configure Terraform/OpenTofu source and version constraints | `pkg/config/config.go:MetadataTerraform` |
| `engine` | Configure an IaC engine for command execution | `pkg/config/engine.go` |
| `inputs` | Pass variables to Terraform as `-var` flags or `.tfvars` | `pkg/config/config.go:MetadataInputs` |
| `prevent_destroy` | Prevent accidental destruction of a unit | `pkg/config/config.go:MetadataPreventDestroy` |
| `iam_role` | AWS IAM role to assume for this unit | `pkg/config/config.go:MetadataIamRole` |

### 3. Use built-in HCL functions

Terragrunt provides these functions inside HCL expressions. Reference: `pkg/config/config_helpers.go` (function name constants `FuncName*`).

| Function | Purpose |
|---|---|
| `find_in_parent_folders()` | Find a parent config file by name |
| `path_relative_to_include()` | Get path relative to an included config |
| `path_relative_from_include()` | Get path from an included config to current |
| `get_env()` | Read an environment variable |
| `run_cmd()` | Execute a shell command and capture output |
| `read_terragrunt_config()` | Read another terragrunt.hcl file |
| `get_platform()` | Get the OS platform |
| `get_repo_root()` | Get the Git repository root path |
| `get_path_from_repo_root()` | Get current path relative to repo root |
| `get_terragrunt_dir()` | Get the directory of the current terragrunt.hcl |
| `get_parent_terragrunt_dir()` | Get the parent config directory |
| `get_aws_account_id()` | Get the AWS account ID |
| `sops_decrypt_file()` | Decrypt a SOPS-encrypted file |
| `read_tfvars_file()` | Read a .tfvars file as a map |
| `startswith()` / `endswith()` | String prefix/suffix checks |
| `strcontains()` | String contains check |
| `timecmp()` | Compare two timestamps |
| `mark_as_read()` | Mark a file as "read" by the current unit for filter `reading=` queries |
| `constraint_check()` | Check a version constraint |

### 4. Configure include blocks

Include blocks inherit configuration from a parent file. Key rules:

- **Labeled includes** are the standard: `include "root" { path = find_in_parent_folders("root.hcl") }`
- **Bare includes** (without a label) are deprecated. The `bare-include` strict control enforces this. Reference: `internal/strict/controls/controls.go:BareInclude`
- Use `expose = true` to access the parent's locals and dependencies in the child.
- Use `merge_strategy` to control how included config is merged with the child.

Reference: `pkg/config/include.go:IncludeConfig`, `pkg/config/include.go:parseIncludedConfig`

### 5. Configure dependency blocks

Dependency blocks allow a unit to reference another unit's outputs:

```
dependency "vpc" {
  config_path = "../vpc"
}
```

Key fields:
- `config_path` — path to the dependency unit
- `enabled` — whether the dependency is active
- `mock_outputs` — mock values used during `plan` when the dependency hasn't been applied
- `mock_outputs_allowed_terraform_commands` — commands that can use mock outputs
- `skip_outputs` — skip fetching outputs (use inputs instead, deprecated)
- `inputs` — read dependency inputs (deprecated, use outputs instead)

Reference: `pkg/config/dependency.go:Dependency`

### 6. Configure stack files

Stack files (`terragrunt.stack.hcl`) define collections of units and nested stacks:

```
unit "vpc" {
  source = "git::https://github.com/example/vpc.git//?ref=v1.0"
  path   = "network/vpc"
}

stack "services" {
  source = "./services"
  path   = "services"
  values = { env = "dev" }
}
```

Key fields for `unit` blocks:
- `source` — the Terraform/OpenTofu module source
- `path` — the destination path under `.terragrunt-stack/`
- `values` — HCL values passed to the unit
- `no_dot_terragrunt_stack` — skip stack directory nesting
- `no_validation` — skip validation for this unit

Key fields for `stack` blocks: same as `unit` plus nested stack generation.

Reference: `pkg/config/stack.go:Unit`, `pkg/config/stack.go:Stack`, `pkg/config/stack.go:GenerateStackFile`

### 7. Configure remote state

Remote state backends are configured in the `remote_state` block:

```
remote_state {
  backend = "s3"
  config = {
    bucket         = "my-state-bucket"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "my-lock-table"
  }
}
```

Supported backends: `s3` (`internal/remotestate/backend/s3/`), `gcs` (`internal/remotestate/backend/gcs/`).

Reference: `pkg/config/config.go:MetadataRemoteState`, `internal/remotestate/backend/`

### 8. Configure generate blocks

Generate blocks create files in the unit's working directory before running Terraform:

```
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite"
  contents  = <<EOF
provider "aws" {
  region = "us-east-1"
}
EOF
}
```

Reference: `pkg/config/config.go:MetadataGenerateConfigs`, `internal/codegen/generate.go`

## Validation

- Run `terragrunt hcl validate --working-dir <dir>` to validate HCL syntax.
- Run `terragrunt render --working-dir <dir>` to render the final configuration.
- Run `terragrunt stack generate --working-dir <dir>` to test stack generation.
- Verify dependency outputs resolve: `terragrunt run -- plan --working-dir <dir>`.

## Failure Handling

- If `find_in_parent_folders()` fails, ensure a parent file (e.g., `root.hcl`) exists in a parent directory. Do not use `terragrunt.hcl` as the root file (the `root-terragrunt-hcl` strict control enforces this).
- If dependency outputs are unavailable during `plan`, use `mock_outputs` in the dependency block.
- If include merge conflicts occur, check the `merge_strategy` setting.
- If bare include errors appear, add a label to the include block.

## Source Index

| Anchor | Relevance |
|---|---|
| `pkg/config/config.go:TerragruntConfig` | Core unit configuration struct |
| `pkg/config/config.go:ReadTerragruntConfig` | Main config parsing entry point |
| `pkg/config/config.go:MetadataRemoteState` | remote_state block metadata |
| `pkg/config/config.go:MetadataGenerateConfigs` | generate block metadata |
| `pkg/config/config.go:MetadataInputs` | inputs block metadata |
| `pkg/config/config.go:DefaultTerragruntConfigPath` | Default config file name |
| `pkg/config/stack.go:StackConfig` | Stack configuration struct |
| `pkg/config/stack.go:Unit` | Unit block in stack files |
| `pkg/config/stack.go:Stack` | Stack block in stack files |
| `pkg/config/stack.go:GenerateStackFile` | Stack generation logic |
| `pkg/config/stack.go:DefaultStackFile` | Default stack file name |
| `pkg/config/dependency.go:Dependency` | Dependency block struct |
| `pkg/config/include.go:IncludeConfig` | Include block struct |
| `pkg/config/include.go:parseIncludedConfig` | Include parsing and merge logic |
| `pkg/config/config_helpers.go:FuncNameFindInParentFolders` | Built-in HCL function |
| `pkg/config/engine.go` | Engine block configuration |
| `pkg/config/locals.go` | Locals block handling |
| `internal/remotestate/backend/s3/` | S3 backend implementation |
| `internal/remotestate/backend/gcs/` | GCS backend implementation |
| `internal/codegen/generate.go` | Generate block code generation |

## Composition

- **Same-layer exclusions**: `terragrunt-discovery-filter`, `terragrunt-strict-experiments`. A focused config prompt selects only this skill.
- **Cross-layer companion**: `terragrunt-development`. When creating, modifying, or validating config-related source code in the repository, both skills may co-trigger. Explanation or diagnosis of config behavior selects only this skill.

## Freshness Triggers

Stale when `pkg/config/config.go`, `pkg/config/stack.go`, `pkg/config/dependency.go`, `pkg/config/include.go`, `pkg/config/config_helpers.go`, or `internal/remotestate/backend/` changes at the tracked commit.
