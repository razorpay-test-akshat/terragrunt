---
name: terragrunt-config
description: >-
  Author, modify, and debug Terragrunt HCL configuration files (terragrunt.hcl).
  Helps with dependency blocks, include blocks, locals, inputs, remote_state,
  generate blocks, hooks, feature flags, variables, exclude patterns, and
  terraform/terragrunt version constraints. Triggers on prompts like "add a
  dependency block", "configure remote state", "set up include with expose",
  "add locals to terragrunt.hcl", or "fix a terragrunt config error". Does not
  trigger for Terraform module authoring, generic HCL syntax questions, or
  Terragrunt stack files (use terragrunt-stacks).
---

# terragrunt-config

## Activation

- Single active skill: `USING terragrunt-config SKILL — <current action>`
- Composed with development companion: `USING terragrunt-development,terragrunt-config SKILLS — <current action>`

## Scope

- Authoring and modifying Terragrunt HCL configuration files (`terragrunt.hcl`, `terragrunt.hcl.json`).
- Config block types: `dependency`, `dependencies`, `include`, `locals`, `inputs`, `remote_state`, `terraform`, `generate`, `hook`, `feature`, `variable`, `exclude`, `engine`, `prevent_destroy`, `iam_role`, `download_dir`, `terraform_binary`, `terraform_version_constraint`, `terragrunt_version_constraint`.
- Include/dependency resolution order and merging semantics.
- Strict controls that affect config syntax (deprecated-configs, bare-include, root-terragrunt-hcl).

### Exclusions

- Terragrunt stack files (`terragrunt.stack.hcl`) — use `terragrunt-stacks`.
- Writing integration tests — use `terragrunt-testing`.
- Build, lint, mock generation, and CI workflow — use `terragrunt-development`.
- Terraform/OpenTofu module authoring (.tf files) — not a Terragrunt config task.

## Inputs

- Path to the `terragrunt.hcl` or `terragrunt.hcl.json` file to modify.
- Description of the desired config change (e.g., "add a dependency on the VPC module").
- Existing config content, if modifying.

## Workflow

1. Identify the config block type needed. Reference the block metadata constants in `pkg/config/config.go:Metadata*` (e.g., `MetadataDependency`, `MetadataInclude`, `MetadataRemoteState`, `MetadataInputs`, `MetadataLocals`, `MetadataGenerateConfigs`).
2. For `dependency` blocks, reference `pkg/config/dependency.go:Dependency` for the struct fields: `config_path` (required), `enabled`, `skip_outputs`, `mock_outputs`, `mock_outputs_allowed_terraform_commands`, `mock_outputs_merge_strategy_with_state`.
3. For `include` blocks, reference `pkg/config/include.go:IncludeConfig` and `pkg/config/include.go:parseIncludedConfig`. Include blocks support labels, `path`, `expose`, and `merge_strategy`. Bare include (without label) is deprecated under the `bare-include` strict control.
4. For `remote_state` blocks, reference `internal/remotestate/` for backend configurations (S3, GCS, etc.).
5. For `locals`, reference `pkg/config/locals.go`. Locals are evaluated first and can reference other locals and built-in functions.
6. For `inputs`, reference `pkg/config/config.go:TerragruntConfig`. Inputs can reference `dependency.*.outputs`, `include.*.inputs`, and `local.*` values.
7. For `generate` blocks, reference `pkg/config/config.go:MetadataGenerateConfigs` and `internal/codegen/`. Generate blocks produce files at apply time.
8. For `hook` blocks, reference the hook execution in `internal/runner/run/`. Hooks run before or after Terraform commands.
9. For `feature` blocks, reference `pkg/config/feature_flag.go`. Feature flags allow conditional config.
10. For `variable` blocks, reference `pkg/config/variable.go`. Variables can be passed via CLI, env vars, or var files.
11. For `exclude` blocks, reference `pkg/config/exclude.go`. Exclude patterns filter units from `run --all`.
12. Check strict controls in `internal/strict/controls/controls.go` that may affect the config syntax (e.g., `RootTerragruntHCL` prevents using `terragrunt.hcl` as root, `BareInclude` prevents unlabeled include blocks, `SkipDependenciesInputs` prevents reading inputs from dependencies).
13. Validate the config by checking field names against the HCL struct tags in the relevant source files.

## Validation

- Ensure all required attributes are present for the block type (e.g., `config_path` for dependency, `path` for include).
- Ensure include block has a label (bare include is deprecated).
- Ensure `remote_state` backend type is valid (s3, gcs, http, etc.).
- Ensure `dependency` config paths are relative or absolute as appropriate.
- Check that no deprecated config syntax is used without acknowledging strict controls.

## Failure Handling

- If a config field name is uncertain, search for the `hcl:"field_name"` struct tag in the relevant `pkg/config/*.go` file.
- If include/dependency resolution fails, check `pkg/config/include.go:parseIncludedConfig` for the partial-parse behavior during graph generation.
- If strict control errors appear, reference `internal/strict/controls/controls.go` for the control name and error message.

## Source Index

- `pkg/config/config.go` — `TerragruntConfig`, `Metadata*` constants, `ReadTerragruntConfig`, `DefaultTerragruntConfigPath`
- `pkg/config/dependency.go` — `Dependency`, `Dependencies`, `dependencyOutputCache`
- `pkg/config/include.go` — `IncludeConfig`, `parseIncludedConfig`
- `pkg/config/locals.go` — locals parsing and evaluation
- `pkg/config/feature_flag.go` — feature flag blocks
- `pkg/config/variable.go` — variable blocks
- `pkg/config/exclude.go` — exclude patterns
- `pkg/config/options.go` — TerragruntOptions config block
- `pkg/config/telemetry.go` — telemetry config block
- `pkg/config/engine.go` — engine config block
- `internal/remotestate/` — remote state backend implementations
- `internal/codegen/` — code generation for `generate` blocks
- `internal/strict/controls/controls.go` — strict control definitions affecting config syntax
- `internal/experiment/experiment.go` — experiment names that may affect config behavior

## Freshness Triggers

- Changes to `pkg/config/*.go` struct definitions or HCL tags.
- New strict controls added to `internal/strict/controls/controls.go`.
- New experiment names in `internal/experiment/experiment.go`.
- Changes to `internal/remotestate/` backend configurations.
