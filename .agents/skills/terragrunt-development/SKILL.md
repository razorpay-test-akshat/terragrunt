---
name: terragrunt-development
description: >-
  Contributor companion for Terragrunt development. Covers build, lint, test,
  mock generation, tool management, CI gates, and release workflow. Triggers on
  prompts like "set up my development environment", "fix a golangci-lint
  error", "generate mocks", "run the linter", or "understand the CI pipeline".
  Does not trigger for authoring terragrunt.hcl configs (use
  terragrunt-config), creating stacks (use terragrunt-stacks), or writing
  integration tests (use terragrunt-testing). Composes with task skills when
  creating or modifying repository artifacts.
---

# terragrunt-development

## Activation

- Single active skill: `USING terragrunt-development SKILL — <current action>`
- Composed with task skills: `USING terragrunt-development,<task-skill-names> SKILLS — <current action>` (development first, remaining task names in ASCII order)

## Scope

- Build, lint, test, and mock generation workflows.
- Tool version management via mise.
- CI pipeline structure and gate dependencies.
- Pre-commit hooks and formatting.
- Release and signing pipeline.
- Repository architecture and public API boundaries for contributors.

### Exclusions

- Authoring `terragrunt.hcl` config files — use `terragrunt-config`.
- Authoring `terragrunt.stack.hcl` files — use `terragrunt-stacks`.
- Writing integration tests — use `terragrunt-testing`.
- Generic Go language guidance not specific to this repository.

## Architecture and Public Boundary Map

- Entry point: `main.go:main` creates the CLI app via `internal/cli/app.go:NewApp`.
- Commands: `internal/cli/commands/commands.go:New` defines all CLI commands grouped into categories (Main, Catalog, Discovery, Configuration, Shortcuts).
- Config parsing: `pkg/config/config.go:ReadTerragruntConfig` is the main config parsing entry point.
- Stack management: `internal/cli/commands/stack/stack.go:RunGenerate` is the stack command entry point.
- Runner: `internal/runner/run/` contains the core execution logic for `terragrunt run`.
- Remote state: `internal/remotestate/` contains backend implementations.
- Engine: `internal/engine/` contains IaC engine integration.
- Telemetry: `internal/telemetry/` contains OpenTelemetry instrumentation.
- Strict controls: `internal/strict/controls/controls.go:New` defines all strict controls.
- Experiments: `internal/experiment/experiment.go:NewExperiments` defines all experiment names and statuses.

## Change-Surface to Validation Matrix

| Change surface | Build | Lint | Base test | Integration test |
|---|---|---|---|---|
| `pkg/config/*.go` | `make build` | `make run-lint` | `go test ./...` | `go test -tags=tofu ./test/` |
| `internal/cli/commands/**/*.go` | `make build` | `make run-lint` | `go test ./...` | `go test -tags=tofu ./test/` |
| `internal/stacks/**/*.go` | `make build` | `make run-lint` | `go test ./...` | `go test -tags=tofu ./test/ -run TestStack` |
| `internal/runner/**/*.go` | `make build` | `make run-lint` | `go test ./...` | `go test -tags=tofu ./test/` |
| `internal/remotestate/**/*.go` | `make build` | `make run-lint` | `go test ./...` | `go test -tags=aws ./test/` |
| `internal/strict/**/*.go` | `make build` | `make run-lint` | `go test ./...` | `go test -tags=deprecated ./test/` |
| `internal/engine/**/*.go` | `make build` | `make run-lint` | `go test ./...` | `go test -tags=engine ./test/` |
| `.golangci.yml` | — | `make run-lint` (full, not incremental) | — | — |
| `Makefile` | `make build` | `make run-lint` | — | — |
| `mise.toml` / `mise.cicd.toml` | — | — | — | CI uses mise to install deps |

## Inputs

- Description of the development task (e.g., "fix a lint error", "set up dev environment").
- Error output from lint or test, if debugging.
- Target package or file path, if known.

## Workflow

1. **Tool setup**: Use `mise.toml` for local development. Run `mise install` to install Go 1.26, OpenTofu, golangci-lint, and other tools. Reference `mise.toml` for exact versions. The CI profile uses `mise.cicd.toml` with additional tools (go-junit-report, pre-commit, gcloud, awscli, tflint, terraform, pipx, codespell).
2. **Build**: Run `make build` or `go build -o terragrunt .` from the repo root. The build uses `CGO_ENABLED=0` and embeds the git version via ldflags.
3. **Lint**: Run `make run-lint` for full lint or `make run-lint-incremental` for new issues only (uses `--new-from-merge-base=main`). The lint target extracts build tags from `go:build` directives via the `LINT_TAGS` variable in `Makefile` and passes them as `GOFLAGS="-tags=$(LINT_TAGS)"`. Reference `.golangci.yml` for the linter configuration (v2 format, extensive linter list).
4. **Format**: Run `make fmt` for `gofmt` or `make fmtcheck` for `goimports` via pre-commit. Pre-commit config in `.pre-commit-config.yaml` runs `tofu-fmt` and `goimports`.
5. **Test**: Base tests run with `go test -v ./... -timeout 45m` (reference `.github/workflows/base-test.yml`). Integration tests use build tags and are selected via the CI matrix in `.github/workflows/integration-test.yml`.
6. **Mock generation**: Run `make generate-mocks` which executes `go generate ./...`. Mockgen directives are in `internal/tf/getproviders/provider.go` and `internal/tf/getproviders/lock.go` using `go.uber.org/mock/mockgen`. Mocks are generated with `-source=$GOFILE -destination=mocks/mock_$GOFILE -package=mocks`.
7. **Fuzz**: Run `make fuzz` to execute fuzz tests across all packages.
8. **License check**: Run `make license-check` which uses `licensei` to verify licenses.
9. **CI gate structure**: Reference `.github/workflows/ci.yml`. Fast feedback gates: `lint`, `precommit`, `go_mod_tidy_check`. After those pass: `base_tests` and `build`. After those pass: `integration_tests` and `oidc_integration_tests`. Other checks (`codespell`, `markdownlint`, `license_check`, `install_script_test`, `fuzz`) run in parallel.
10. **Release**: Tag-based. Push a tag matching `v*`, `alpha*`, or `beta*` to trigger `.github/workflows/release.yml`. The release workflow reuses `build.yml` for building and signing, then uploads assets to the GitHub release with GPG and cosign signing.

## Validation

- After any code change, run `make build` to verify compilation.
- Run `make run-lint` to verify linting passes.
- Run `go test -v ./...` for base tests.
- Run `go test -tags=tofu -v ./test/` for integration tests with OpenTofu.
- If mocks were modified, run `make generate-mocks` and verify generated files are committed.

## Failure Handling

- If lint fails with unknown linter errors, check `.golangci.yml` for the linter configuration and the `LINT_TAGS` extraction in `Makefile`.
- If build fails, check `go.mod` for the Go version (1.26) and `go.sum` for dependency consistency.
- If tests fail due to missing tools, run `mise install` to install dependencies.
- If mock generation fails, ensure `mockgen` is installed via mise and the `//go:generate` directive is correct.
- If CI fails, check the specific workflow file in `.github/workflows/` for the job definition and dependencies.

## Composition Rules

- **Repository artifact change in a task domain**: Compose with the applicable task skill(s). For example, modifying a config block in `pkg/config/dependency.go` triggers `terragrunt-development` + `terragrunt-config`. Adding a stack generation feature triggers `terragrunt-development` + `terragrunt-stacks`. Adding an integration test triggers `terragrunt-development` + `terragrunt-testing`.
- **Contributor or quality work only** (e.g., fixing a lint error, setting up tools): Activate `terragrunt-development` alone.
- **Explanation or diagnosis without a change** (e.g., "how does config parsing work?"): Activate the applicable task skill alone, not this companion.
- **Generic language task not grounded in this repository** (e.g., "how to write Go generics"): No skill activates.

## Source Index

- `Makefile` — `build`, `run-lint`, `run-lint-incremental`, `run-lint-fix`, `generate-mocks`, `fuzz`, `fmt`, `fmtcheck`, `license-check` targets
- `mise.toml` — local development tool versions (go, opentofu, golangci-lint, licensei, mockgen, gopls, goimports)
- `mise.cicd.toml` — CI-specific tool versions (go-junit-report, pre-commit, gcloud, awscli, tflint, terraform, pipx, codespell)
- `.golangci.yml` — golangci-lint v2 configuration with enabled linters and exclusions
- `.pre-commit-config.yaml` — pre-commit hooks (tofu-fmt, goimports)
- `main.go:main` — application entry point
- `internal/cli/app.go:NewApp` — CLI app creation
- `internal/cli/commands/commands.go:New` — command registration and categories
- `internal/tf/getproviders/provider.go` — mockgen directive
- `internal/tf/getproviders/lock.go` — mockgen directive
- `.github/workflows/ci.yml` — CI pipeline with gate dependencies
- `.github/workflows/base-test.yml` — base test execution
- `.github/workflows/integration-test.yml` — integration test matrix
- `.github/workflows/lint.yml` — lint execution with feature flags
- `.github/workflows/release.yml` — release pipeline with signing
- `CODEOWNERS` — repository ownership

## Freshness Triggers

- Changes to `Makefile` targets or the `LINT_TAGS` extraction logic.
- Changes to `mise.toml` or `mise.cicd.toml` tool versions.
- Changes to `.golangci.yml` linter configuration.
- Changes to `.github/workflows/*.yml` CI pipeline structure.
- New `//go:generate` directives for mockgen.
- Changes to `internal/cli/commands/commands.go:New` command structure.
- New experiments or strict controls affecting the contributor workflow.
