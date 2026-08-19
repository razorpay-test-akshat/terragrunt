---
name: terragrunt-strict-experiments
description: >
  Work with Terragrunt's strict controls and experiment system in the repository codebase.
  Add new strict controls for deprecated features, register new experiments,
  and understand the control/experiment lifecycle, categories, and status system.
  Triggers on: "add a strict control", "register a new experiment",
  "deprecate a flag or command", "what experiments are active",
  "enable strict mode behavior", "add a deprecated-configs control".
  Does not trigger on: writing terragrunt.hcl files (use terragrunt-configuration),
  discovery or filter queries (use terragrunt-discovery-filter),
  repository contributor tasks unrelated to strict/experiment code (use terragrunt-development).
---

# Terragrunt Strict Controls and Experiments

## Activation

When this skill is active, output:

```
USING terragrunt-strict-experiments SKILL — <current action>
```

When composed with the development companion:

```
USING terragrunt-development terragrunt-strict-experiments SKILLS — <current action>
```

## Scope

Working with Terragrunt's strict control and experiment systems in the repository code:

- Adding new strict controls for deprecated features
- Registering new experiments
- Understanding the control/experiment lifecycle and status system
- Understanding the category system for controls

### Exclusions

- Writing HCL configuration files → `terragrunt-configuration`
- Discovery and filter queries → `terragrunt-discovery-filter`
- General repository contributor tasks → `terragrunt-development`

## Inputs

- The deprecated feature or behavior to control
- The experimental feature to register
- Whether the control/experiment is lifecycle or stage category

## Workflow

### 1. Understand the strict controls system

Strict controls enforce that deprecated features produce errors instead of warnings. Reference: `internal/strict/strict.go` (package strict), `internal/strict/controls/controls.go:New`

Controls are organized into two categories:

| Category | Purpose | Reference |
|---|---|---|
| Lifecycle controls | Prevent use of deprecated commands, flags, env vars, configs | `internal/strict/controls/controls.go:lifecycleCategory` |
| Stage controls | Control behavior changes between Terragrunt versions | `internal/strict/controls/controls.go:stageCategory` |

### 2. Understand the Control struct

Each control is defined as a `Control` struct. Reference: `internal/strict/controls/control.go:Control`

| Field | Type | Purpose |
|---|---|---|
| `Name` | `string` | Unique control identifier (kebab-case) |
| `Description` | `string` | Human-readable description |
| `Error` | `error` | Error message when strict mode is enabled |
| `Warning` | `string` | Warning message when strict mode is disabled |
| `Category` | `*Category` | Lifecycle or Stage category |
| `Status` | `Status` | Active or Completed |
| `Subcontrols` | `Controls` | Nested controls under this control |

### 3. Understand the Status system

Controls have a status that determines their behavior. Reference: `internal/strict/status.go:Status`

| Status | Behavior |
|---|---|
| Active (default) | Produces a warning unless strict mode is enabled, then produces an error |
| Completed | Control is permanently enforced; the deprecated behavior is removed |

### 4. Add a new strict control

To add a new strict control:

1. Define a name constant in `internal/strict/controls/controls.go`:
   ```go
   const MyNewControl = "my-new-control"
   ```

2. Add a `&Control{}` entry in the `New()` function's returned `strict.Controls` slice:
   ```go
   &Control{
       Name:        MyNewControl,
       Description: "Prevents the use of the deprecated ...",
       Error:       errors.New("The ... is no longer supported. ..."),
       Warning:     "The ... is deprecated and will be removed ...",
       Category:    lifecycleCategory, // or stageCategory
   },
   ```

3. Register the control in the TerragruntOptions strict controls initialization.

4. Add documentation in `docs/src/content/docs/04-reference/03-strict-controls.mdx`.

5. Add integration tests in `test/integration_strict_test.go` or `test/integration_deprecated_test.go`.

Reference: `internal/strict/controls/controls.go:New` for the complete registration pattern.

### 5. Understand the experiment system

Experiments enable opt-in features before stabilization. Reference: `internal/experiment/experiment.go:NewExperiments`

Experiments have a lifecycle:

| Status | Behavior | Reference |
|---|---|---|
| `StatusOngoing` | Experiment is active and must be explicitly enabled | `internal/experiment/experiment.go:StatusOngoing` |
| `StatusCompleted` | Experiment is permanently enabled (no flag needed) | `internal/experiment/experiment.go:StatusCompleted` |

### 6. Understand the Experiment struct

Reference: `internal/experiment/experiment.go:Experiment`

| Field | Type | Purpose |
|---|---|---|
| `Name` | `string` | Experiment identifier |
| `Enabled` | `bool` | Whether the experiment is enabled |
| `Status` | `byte` | `StatusOngoing` or `StatusCompleted` |

### 7. Register a new experiment

To add a new experiment:

1. Define a name constant in `internal/experiment/experiment.go`:
   ```go
   const MyNewExperiment = "my-new-experiment"
   ```

2. Add an entry in `NewExperiments()`:
   ```go
   {
       Name: MyNewExperiment,
   },
   ```
   (Omit `Status` for an ongoing experiment, or set `Status: StatusCompleted` for a completed one.)

3. Use `exps.Evaluate(MyNewExperiment)` to check if the experiment is enabled in code.

4. Add documentation in `docs/src/content/docs/04-reference/04-experiments.md` with:
   - What the experiment does
   - How to provide feedback
   - Criteria for stabilization

5. Add integration tests.

Reference: `internal/experiment/experiment.go:NewExperiments` for the complete registration pattern.

### 8. Understand current experiments

Currently active (ongoing) experiments. Reference: `internal/experiment/experiment.go:NewExperiments`

| Experiment | Purpose |
|---|---|
| `symlinks` | Resolve symlinks during unit discovery |
| `cas` | Content Addressable Storage for Git repos |
| `iac-engine` | Pluggable IaC engines |
| `dependency-fetch-output-from-state` | Fetch dependency outputs from state files |

Completed experiments (permanently enabled): `cli-redesign`, `stacks`, `report`, `runner-pool`, `auto-provider-cache-dir`, `filter-flag`.

## Validation

- Run `terragrunt --strict-mode <command>` to verify the control triggers an error.
- Run `terragrunt <command>` (without strict mode) to verify the control produces a warning.
- Run `terragrunt --experiment <name> <command>` to verify an experiment is enabled.
- Run existing integration tests: `go test -run 'TestStrict*' ./test/` and `go test -run 'TestDeprecated*' ./test/`.

## Failure Handling

- If a control does not trigger, verify it is registered in `New()` and that the deprecated code path checks `strict.Evaluate(controlName)`.
- If an experiment does not activate, verify it is registered in `NewExperiments()` and that `StatusOngoing` is set for ongoing experiments.
- If a completed experiment warning appears, the experiment flag is no longer needed and `NotifyCompletedExperiments` logs a warning.

## Source Index

| Anchor | Relevance |
|---|---|
| `internal/strict/strict.go` | Package strict declaration and documentation |
| `internal/strict/controls/controls.go:New` | All strict control registrations |
| `internal/strict/controls/control.go:Control` | Control struct definition |
| `internal/strict/category.go:Category` | Category struct (Lifecycle, Stage) |
| `internal/strict/status.go:Status` | Status constants (Active, Completed) |
| `internal/strict/controls/deprecated_command.go` | Example control implementation |
| `internal/strict/controls/deprecated_flag_name.go` | Example control implementation |
| `internal/strict/controls/deprecated_env_var.go` | Example control implementation |
| `internal/experiment/experiment.go:NewExperiments` | All experiment registrations |
| `internal/experiment/experiment.go:Experiment` | Experiment struct definition |
| `internal/experiment/experiment.go:StatusOngoing` | Ongoing status constant |
| `internal/experiment/experiment.go:StatusCompleted` | Completed status constant |
| `internal/experiment/experiment.go:Evaluate` | Experiment evaluation method |
| `internal/experiment/experiment.go:EnableExperiment` | Enable experiment by name |
| `internal/experiment/experiment.go:ExperimentMode` | Enable all ongoing experiments |
| `internal/experiment/warnings.go` | Completed experiment warnings |
| `docs/src/content/docs/04-reference/03-strict-controls.mdx` | User-facing strict controls docs |
| `docs/src/content/docs/04-reference/04-experiments.md` | User-facing experiments docs |
| `test/integration_strict_test.go` | Strict controls integration tests |
| `test/integration_deprecated_test.go` | Deprecated features integration tests |

## Composition

- **Same-layer exclusions**: `terragrunt-configuration`, `terragrunt-discovery-filter`. A focused strict/experiment prompt selects only this skill.
- **Cross-layer companion**: `terragrunt-development`. When creating, modifying, or validating strict/experiment source code in the repository, both skills may co-trigger. Explanation or diagnosis of strict/experiment behavior selects only this skill.

## Freshness Triggers

Stale when `internal/strict/controls/controls.go`, `internal/strict/controls/control.go`, `internal/strict/status.go`, `internal/experiment/experiment.go`, `docs/src/content/docs/04-reference/03-strict-controls.mdx`, or `docs/src/content/docs/04-reference/04-experiments.md` changes at the tracked commit.
