---
name: terragrunt-stacks
description: >-
  Create and manage Terragrunt stacks using terragrunt.stack.hcl files.
  Helps with defining units, nested stacks, stack values, stack generation,
  clean, and output commands. Triggers on prompts like "create a Terragrunt
  stack", "add units to my stack", "configure stack values for dev and prod",
  "generate a stack", or "run stack clean". Does not trigger for regular
  terragrunt.hcl config authoring (use terragrunt-config), writing tests
  (use terragrunt-testing), or Terraform module creation.
---

# terragrunt-stacks

## Activation

- Single active skill: `USING terragrunt-stacks SKILL — <current action>`
- Composed with development companion: `USING terragrunt-development,terragrunt-stacks SKILLS — <current action>`

## Scope

- Authoring `terragrunt.stack.hcl` files with `unit`, `stack`, and `locals` blocks.
- Stack generation, clean, and output workflows via the `terragrunt stack` command.
- Stack values via `terragrunt.values.hcl` files.
- Unit and stack source paths, output paths, and value propagation.
- Worktree creation for git-filtered stack operations.

### Exclusions

- Regular `terragrunt.hcl` config blocks (dependency, include, inputs, etc.) — use `terragrunt-config`.
- Writing integration tests for stacks — use `terragrunt-testing`.
- Build, lint, and CI workflow — use `terragrunt-development`.

## Inputs

- Path to the `terragrunt.stack.hcl` file or directory to operate on.
- Description of the desired stack change (e.g., "add a unit for the VPC module").
- Environment-specific values, if applicable.

## Workflow

1. Identify the stack file at `terragrunt.stack.hcl` in the working directory. Reference `pkg/config/stack.go:DefaultStackFile`.
2. For `unit` blocks, reference `pkg/config/stack.go:Unit` for fields: `name` (label), `source` (required), `path` (required), `values` (optional), `no_dot_terragrunt_stack` (optional), `no_validation` (optional).
3. For `stack` blocks (nested stacks), reference `pkg/config/stack.go:Stack` for fields: `name` (label), `source` (required), `path` (required), `values` (optional), `no_dot_terragrunt_stack` (optional), `no_validation` (optional).
4. For `locals` in stack files, reference `pkg/config/stack.go:StackConfigFile:Locals`. Locals are evaluated and available to units and stacks.
5. For stack values, create or modify `terragrunt.values.hcl` files. Reference `pkg/config/stack.go:valuesFile`.
6. For stack generation, reference `internal/stacks/generate/generate.go:GenerateStacks` and `pkg/config/stack.go:GenerateStackFile`. Generation creates units in `.terragrunt-stack/` directory (`pkg/config/stack.go:StackDir`).
7. For stack clean, reference `internal/stacks/clean/` which removes generated stack directories.
8. For stack output, reference `internal/stacks/output/` which collects outputs from generated units.
9. The `terragrunt stack` command is implemented in `internal/cli/commands/stack/stack.go:RunGenerate` which sets `opts.TerragruntStackConfigPath` and calls `GenerateStackFile`.
10. When git filters are present, worktrees are created via `internal/worktrees/` — reference `internal/cli/commands/stack/stack.go:RunGenerate` for the worktree creation flow.
11. Stack generation uses topological ordering to prevent race conditions — reference `internal/stacks/generate/generate.go:GenerateStacks` and `internal/stacks/generate/generate.go:StackNode`.

## Validation

- Ensure each `unit` and `stack` block has `source` and `path` attributes.
- Ensure `source` paths resolve to valid directories or modules.
- Ensure `path` values are relative and do not collide between units.
- Run `terragrunt stack generate` to verify generation succeeds.
- Check that `.terragrunt-stack/` directory is created with expected unit directories.
- Run `terragrunt stack clean` to verify clean removes generated directories.

## Failure Handling

- If generation fails, check `internal/stacks/generate/generate.go:GenerateStacks` for the topological ordering error messages.
- If a unit source is not found, verify the `source` path is relative to the stack file directory.
- If worktree creation fails, check `internal/worktrees/` for git-related errors.
- If values are not propagated, check `terragrunt.values.hcl` file location and syntax.

## Source Index

- `pkg/config/stack.go` — `StackConfigFile`, `StackConfig`, `Unit`, `Stack`, `GenerateStackFile`, `DefaultStackFile`, `StackDir`, `valuesFile`
- `internal/stacks/generate/generate.go` — `GenerateStacks`, `StackNode`, `ListStackFiles`
- `internal/stacks/clean/` — stack clean implementation
- `internal/stacks/output/` — stack output collection
- `internal/cli/commands/stack/stack.go` — `RunGenerate`, stack command entry point
- `internal/cli/commands/stack/output.go` — stack output command
- `internal/worktrees/` — worktree management for git-filtered stack operations
- `internal/worker/` — worker pool for parallel stack operations

## Freshness Triggers

- Changes to `pkg/config/stack.go` struct definitions (`Unit`, `Stack`, `StackConfigFile`).
- Changes to `internal/stacks/generate/generate.go` generation logic.
- Changes to `internal/cli/commands/stack/` command implementation.
- New stack-related experiments in `internal/experiment/experiment.go`.
