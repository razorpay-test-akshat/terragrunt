---
name: terragrunt-testing
description: >-
  Write and modify integration tests for Terragrunt using the fixture-based
  testing pattern. Helps with creating test fixtures, using RunTerragrunt
  helpers, applying build tags, and following the integration test conventions.
  Triggers on prompts like "add an integration test", "create a test fixture",
  "write a test for a new terragrunt command", or "fix a failing integration
  test". Does not trigger for running tests (use terragrunt-development),
  authoring terragrunt.hcl configs (use terragrunt-config), or generic Go
  testing questions.
---

# terragrunt-testing

## Activation

- Single active skill: `USING terragrunt-testing SKILL — <current action>`
- Composed with development companion: `USING terragrunt-development,terragrunt-testing SKILLS — <current action>`

## Scope

- Writing integration tests in the `test/` directory following the established fixture-based pattern.
- Creating test fixture directories under `test/fixtures/`.
- Using test helpers from `test/helpers/package.go` and `test/helpers/test_helpers.go`.
- Applying build tags to categorize tests for CI matrix execution.
- Writing tests that use `RunTerragrunt`, `CopyEnvironment`, and assertion helpers.

### Exclusions

- Running tests, lint, or build commands — use `terragrunt-development`.
- Authoring `terragrunt.hcl` config files — use `terragrunt-config`.
- Authoring `terragrunt.stack.hcl` files — use `terragrunt-stacks`.
- Writing Go unit tests for internal packages (unless they follow the fixture-based pattern).

## Inputs

- Description of the feature or command to test.
- Path to the relevant command implementation (e.g., `internal/cli/commands/run/run.go`).
- Existing test patterns to follow, if specified.

## Workflow

1. Identify the test category and target. Integration tests live in `test/integration_*_test.go` and use build tags for CI matrix selection.
2. Determine the build tag. Reference the CI matrix in `.github/workflows/integration-test.yml` for available tags: `tofu`, `aws`, `gcp`, `sops`, `ssh`, `tflint`, `windows`, `deprecated`, `mocks`, `parse`, `engine`, `awsgcp`, `docker`, `awsoidc`, `private_registry`. Add a `//go:build <tag>` directive at the top of the test file.
3. Create a fixture directory under `test/fixtures/` if one does not exist. Reference existing fixtures for structure (each typically contains `terragrunt.hcl`, `main.tf`, and `.terraform.lock.hcl`).
4. Use `test/helpers/package.go:RunTerragrunt` to execute Terragrunt commands in tests. This function calls `RunTerragruntRedirectOutput` which calls `RunTerragruntCommand`.
5. Use `test/helpers/package.go:CopyEnvironment` to copy a fixture directory to a temporary location, excluding `.terraform` and `.terragrunt-cache` directories.
6. Use `test/helpers/test_helpers.go` for additional helpers: `CreateFile`, `CreateGitRepo`. Use `test/helpers/package.go:CreateEmptyStateFile` and `test/helpers/package.go:RunTerragruntValidateInputs` for state file creation and input validation.
7. Use `github.com/stretchr/testify/require` and `github.com/stretchr/testify/assert` for assertions, matching the existing test conventions.
8. Reference `test/integration_test.go` for the pattern of defining fixture path constants (e.g., `testFixtureDownload = "fixtures/download"`).
9. For output assertion, use `test/helpers/package.go:RunTerragruntCommandWithOutput` to capture stdout and stderr.
10. For tests that require cloud resources (AWS, GCP), use the appropriate build tag and reference the CI setup scripts in `.github/scripts/setup/`.
11. For tests that require Docker (e.g., testcontainers), use the `docker` build tag and reference `test/helpers/testcontainer_helpers.go`.

## Validation

- Ensure the build tag matches an entry in the CI integration test matrix.
- Ensure the fixture directory contains the necessary files (`terragrunt.hcl`, `main.tf`).
- Ensure `RunTerragrunt` is called with a valid command string.
- Ensure `CopyEnvironment` is used to avoid modifying the source fixture.
- Ensure assertions use `require` for fatal checks and `assert` for non-fatal checks.
- Run `go test -v -tags=<tag> ./test/ -run <TestName>` to verify the test passes locally.

## Failure Handling

- If a test fails due to missing dependencies, check that the build tag matches the CI setup script.
- If `RunTerragrunt` fails, use `RunTerragruntCommandWithOutput` to capture error output for debugging.
- If fixture paths are incorrect, check the constant definition pattern in `test/integration_test.go`.
- If a test requires cloud credentials, ensure it has the appropriate build tag and is skipped locally.

## Source Index

- `test/helpers/package.go` — `RunTerragrunt`, `RunTerragruntCommand`, `RunTerragruntRedirectOutput`, `RunTerragruntCommandWithOutput`, `CopyEnvironment`, `TerraformOutput`, `RunTerragruntValidateInputs`
- `test/helpers/test_helpers.go` — `CreateFile`, `CreateGitRepo`, `CreateEmptyStateFile`, `IsWindows`
- `test/helpers/testcontainer_helpers.go` — Docker/testcontainer helpers
- `test/integration_test.go` — fixture path constant pattern, integration test examples
- `.github/workflows/integration-test.yml` — CI matrix with build tags, setup scripts, and test targets
- `.github/workflows/base-test.yml` — base test execution (`go test -v ./... -timeout 45m`)
- `.github/scripts/setup/` — setup scripts for test dependencies (tofu, terraform, sops, ssh, gcp, engine, etc.)

## Freshness Triggers

- Changes to `test/helpers/package.go` helper function signatures.
- New build tags added to the CI matrix in `.github/workflows/integration-test.yml`.
- New setup scripts in `.github/scripts/setup/`.
- Changes to the test fixture directory structure in `test/fixtures/`.
