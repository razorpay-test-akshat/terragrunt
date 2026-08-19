---
name: terragrunt-development
description: >
  Contribute to the Terragrunt Go codebase. Covers the internal/pkg/test code topology,
  CLI command registration, test fixture architecture, CI pipeline gating, build and
  release process, linting conventions, error handling patterns, and documentation system.
  Triggers on: "add a new CLI command", "run tests for a package", "understand the CI pipeline",
  "add a new test fixture", "build Terragrunt from source", "lint the codebase",
  "add a new flag", "understand the code layout", "release process".
  Does not trigger on: writing terragrunt.hcl files (use terragrunt-configuration),
  discovery or filter queries (use terragrunt-discovery-filter),
  strict controls or experiments (use terragrunt-strict-experiments).
---

# Terragrunt Development

## Activation

When this skill is active alone, output:

```
USING terragrunt-development SKILL — <current action>
```

When composed with task skills:

```
USING terragrunt-development <task-skill-names> SKILLS — <current action>
```

(Task skill names in ASCII order after the development skill.)

## Scope

Repository-specific contributor workflows for the Terragrunt Go codebase:

- Code topology and package layout
- CLI command and flag registration
- Test architecture and fixtures
- CI pipeline and gating
- Build and release process
- Linting and formatting conventions
- Error handling patterns
- Documentation system

### Exclusions

- Configuring Terragrunt HCL files → `terragrunt-configuration`
- Discovery and filter system usage → `terragrunt-discovery-filter`
- Strict controls and experiment system → `terragrunt-strict-experiments`

## Inputs

- The feature, command, or fix to implement
- The package or subsystem affected
- The tests to write or update

## Workflow

### 1. Understand the code topology

Terragrunt uses a standard Go project layout with three top-level source trees:

| Directory | Visibility | Contents |
|---|---|---|
| `internal/` | Private | CLI commands, runners, discovery, filter, strict, experiment, telemetry, engine, remotestate, cache, CAS |
| `pkg/` | Public | Config parsing, logging, options — importable by external code |
| `test/` | Test | Integration tests, fixtures, benchmarks, helpers |

Entry point: `main.go` → `internal/cli/app.go:NewApp` → `internal/cli/commands/commands.go:New`

### 2. Add a new CLI command

Commands are registered in `internal/cli/commands/commands.go:New` by category:

| Category | Order | Commands |
|---|---|---|
| Main commands | 10 | run, stack, exec, backend |
| Catalog commands | 20 | catalog, scaffold |
| Discovery commands | 30 | find, list |
| Configuration commands | 40 | hcl, info, dag, render, help, version, aws-provider-patch |
| OpenTofu shortcuts | 50 | init, validate, plan, apply, destroy, etc. |

To add a new command:

1. Create a package under `internal/cli/commands/<name>/` with:
   - `cli.go` — command definition using `clihelper.Command` struct
   - `<name>.go` — command implementation (the `Run` function)
   - `options.go` — command-specific options (if needed)

2. Register in `internal/cli/commands/commands.go:New` in the appropriate category.

3. The `clihelper.Command` struct requires: `Name`, `Usage`, `Flags`, `Action`. Reference: `internal/cli/commands/run/cli.go:NewCommand` for a complete example.

4. Add tests: unit test in the package (`*_test.go`) and integration test in `test/integration_<name>_test.go`.

### 3. Add a new flag

Flags are defined in `internal/cli/flags/shared/` for shared flags or in the command's own package.

- Shared flags: `internal/cli/flags/shared/` (e.g., `auth.go`, `backend.go`, `filter.go`, `queue.go`)
- Global flags: `internal/cli/flags/global/flags.go`
- Command-specific flags: in the command's `flags.go` file

Reference: `internal/cli/commands/run/flags.go:NewFlags` for a complete flag definition example.

### 4. Understand and use the test architecture

#### Unit tests

- Located in the same package as the code being tested (`*_test.go`)
- Use a `_test` package suffix to test only the public API: `package foo_test`
- Run with: `go test ./path/to/package`
- Run a single test: `go test -run TestFunctionName ./path/to/package`

#### Integration tests

- Located in `test/integration_*_test.go`
- Use test fixtures from `test/fixtures/` (179 fixture directories)
- Run with: `go test ./test/` or `go test -run 'TestPattern*' ./test/`
- Cloud-specific tests use build tags: `GOFLAGS='-tags=aws' go test ./test/`

#### Test helpers

Key helpers in `test/helpers/`:

| Helper | Purpose | Reference |
|---|---|---|
| `RunTerragruntCommand` | Run a Terragrunt CLI command in-process | `test/helpers/test_helpers.go:RunTerragruntCommand` |
| `RunTerragruntCommandWithOutput` | Run and capture stdout/stderr | `test/helpers/test_helpers.go:RunTerragruntCommandWithOutput` |
| `CopyEnvironment` | Copy a fixture to a temp directory | `test/helpers/package.go:CopyEnvironment` |
| `CleanupTerraformFolder` | Remove .terraform, state files | `test/helpers/package.go:CleanupTerraformFolder` |
| `CleanupTerragruntFolder` | Remove .terragrunt-cache | `test/helpers/package.go:CleanupTerragruntFolder` |
| `WrappedBinary` | Detect tofu vs terraform | `test/helpers/package.go:WrappedBinary` |

#### Race tests

- Prefixed with `WithRacing`
- Run with `-race` flag in CI

#### Benchmark tests

- Located in `test/benchmarks/`
- Run with: `go test -bench=. ./test/benchmarks/`

#### Golden file tests

- Used for TUI testing (e.g., catalog command)
- Update with: `go test -v ./internal/cli/commands/catalog/tui/ -run TestTUIInitialOutput -update`
- Reference: `internal/cli/commands/catalog/TESTING.md`

### 5. Add a new test fixture

1. Create a directory under `test/fixtures/<feature-name>/`
2. Add `terragrunt.hcl` (and `main.tf` if needed) with the configuration to test
3. Use placeholders like `__FILL_IN_BUCKET_NAME__` for cloud resources
4. In the integration test, use `helpers.CopyEnvironment(t, "fixtures/<feature-name>")` to copy to a temp dir
5. Use `helpers.RunTerragruntCommandWithOutput(t, "terragrunt <command> --working-dir <path>")` to run

### 6. Run linting

Terragrunt uses golangci-lint v2 with 30+ enabled linters.

```bash
# Run the default linter
make run-lint

# Run with auto-fix
make run-lint-fix

# Run incremental (new issues only)
make run-lint-incremental
```

The linter is feature-flag aware: it extracts `go:build` tags from source files and passes them as `GOFLAGS="-tags=..."`. Reference: `Makefile:run-lint`

Key lint config: `.golangci.yml` (excludes `docs/`, `.github/`, `_test.go` for some linters)

Pre-commit hooks: `.pre-commit-config.yaml` (goimports, tofu-fmt)

### 7. Build Terragrunt

```bash
# Build from source
make build

# Or directly
CGO_ENABLED=0 go build -o terragrunt -ldflags "-s -w" .

# Run locally
go run main.go <command>
```

Reference: `Makefile:build` (uses git tag for version, CGO disabled)

### 8. Understand the CI pipeline

CI runs on every push via `.github/workflows/ci.yml`. The pipeline has gating stages:

```
Stage 1 (parallel, fast feedback):
  lint → precommit → go-mod-tidy-check

Stage 2 (gated on Stage 1):
  base_tests (ubuntu + macos, go test -v ./... -timeout 45m)
  build (all platforms, CGO_ENABLED=0)
  build_no_proxy (main branch only)

Stage 3 (gated on Stage 2):
  integration_tests (requires base_tests + build)
  oidc_integration_tests (requires base_tests + build, OIDC auth)

Also runs in parallel (not gated):
  codespell, markdownlint, license_check, install_script_test, fuzz
```

Tooling is managed by mise: `mise.toml` (Go 1.26.0, OpenTofu 1.11.4, golangci-lint 2.9.0), `mise.cicd.toml` (CI-specific tools including terraform, tflint, gcloud, awscli).

### 9. Understand the release process

Releases are tag-triggered via `.github/workflows/release.yml`:

1. Push a tag (e.g., `v0.58.8` or `alpha2025022501`)
2. `build.yml` builds and signs binaries for all platforms (GPG + Cosign)
3. `release.yml` uploads archives, checksums, and signatures to the GitHub release
4. Maintainer marks the release as latest

Reference: `docs/src/content/docs/07-process/03-releases.mdx`

### 10. Follow error handling conventions

Terragrunt uses a custom `errors` package with stack traces. Reference: `internal/errors/`

- Create custom error types and wrap with `errors.New()` or `errors.Errorf()`
- Wrap external errors immediately: `errors.New(err)` or `errors.Errorf("context: %w", err)`
- Use `errors.IsError()` and `errors.Unwrap()` to inspect underlying errors
- Use `errors.As()` for typed error matching
- Use `errors.ErrorStack(err)` to get the stack trace

### 11. Follow documentation conventions

- User-facing docs are in `docs/src/content/docs/` using Starlight (Astro)
- Update docs before code (Readme Driven Development)
- Use `.mdx` for docs with components, `.md` for plain markdown
- Run markdownlint: `markdownlint --disable MD013 MD024 -- docs`
- Docs are built with Bun and deployed on Vercel

Reference: `docs/src/content/docs/05-community/01-contributing.mdx`

## Change-to-Validation Matrix

| Change type | Lint | Unit tests | Integration tests | Build | Docs |
|---|---|---|---|---|---|
| New CLI command | `make run-lint` | `go test ./internal/cli/commands/<name>/` | `go test -run 'Test<Name>*' ./test/` | `make build` | Add `docs/src/content/docs/04-reference/02-cli/02-commands/` |
| New flag | `make run-lint` | `go test ./internal/cli/flags/` | `go test -run 'Test<Flag>*' ./test/` | `make build` | Update command docs |
| Config block change | `make run-lint` | `go test ./pkg/config/` | `go test -run 'Test<Feature>*' ./test/` | `make build` | Update `docs/src/content/docs/04-reference/01-hcl/` |
| New strict control | `make run-lint` | `go test ./internal/strict/` | `go test -run 'TestStrict*' ./test/` | `make build` | Update `docs/src/content/docs/04-reference/03-strict-controls.mdx` |
| New experiment | `make run-lint` | `go test ./internal/experiment/` | `go test -run 'Test<Experiment>*' ./test/` | `make build` | Update `docs/src/content/docs/04-reference/04-experiments.md` |
| Discovery/filter change | `make run-lint` | `go test ./internal/filter/ ./internal/discovery/` | `go test -run 'TestFilter*' ./test/` | `make build` | Update `docs/src/content/docs/03-features/18-filter/` |

## Validation

- `make run-lint` — must pass before tests run in CI
- `go test ./path/to/package` — unit tests for the changed package
- `go test -run 'TestPattern*' ./test/` — relevant integration tests
- `make build` — verify the project builds
- `go mod tidy && git diff --exit-code go.mod go.sum` — verify go.mod is tidy

## Failure Handling

- If lint fails, run `make run-lint-fix` for auto-fixable issues. For false positives, use `//nolint:<linter> // <reason>` with an explanation.
- If tests fail on macOS but pass on Linux, check for path length issues (use `TMPDIR=/tmp` on macOS) or platform-specific behavior.
- If integration tests fail, ensure OpenTofu is installed (`tofu -version`) and the test fixture is valid.
- If the build fails, check Go version matches `mise.toml` (Go 1.26.0) and `CGO_ENABLED=0` is set.

## Source Index

| Anchor | Relevance |
|---|---|
| `main.go:main` | Application entry point |
| `internal/cli/app.go:NewApp` | CLI app creation |
| `internal/cli/app.go:RunContext` | App execution with telemetry and engine setup |
| `internal/cli/commands/commands.go:New` | All command registrations by category |
| `internal/cli/commands/commands.go:WrapWithTelemetry` | Telemetry wrapping for commands |
| `internal/cli/commands/commands.go:initialSetup` | Command setup (flags, working dir, filters) |
| `internal/cli/commands/shortcuts.go:NewShortcutsCommands` | Shortcut command generation |
| `internal/cli/commands/run/cli.go:NewCommand` | Example command definition |
| `internal/cli/commands/run/run.go:Run` | Run command implementation |
| `internal/clihelper/command.go` | Command struct definition |
| `internal/clihelper/app.go` | App struct definition |
| `internal/errors/` | Custom error package with stack traces |
| `pkg/config/config.go:ReadTerragruntConfig` | Config parsing entry point |
| `pkg/options/options.go:TerragruntOptions` | Options struct |
| `test/helpers/test_helpers.go:RunTerragruntCommand` | Test command runner |
| `test/helpers/package.go:CopyEnvironment` | Test fixture copy helper |
| `test/helpers/package.go:WrappedBinary` | Tofu/Terraform detection |
| `Makefile:build` | Build target |
| `Makefile:run-lint` | Lint target |
| `.golangci.yml` | Linter configuration |
| `.github/workflows/ci.yml` | CI pipeline definition |
| `.github/workflows/release.yml` | Release pipeline definition |
| `mise.toml` | Tool versions |
| `docs/src/content/docs/05-community/01-contributing.mdx` | Contributing guide |
| `docs/src/content/docs/07-process/03-releases.mdx` | Release documentation |
| `CODEOWNERS` | Repository code owners |

## Composition Rules

- **Repository contributor or quality prompt** (e.g., "add a new command", "run tests", "fix a lint error") → this skill alone.
- **Domain explanation or diagnosis without a code change** (e.g., "how does config work") → the applicable task skill alone (`terragrunt-configuration`, `terragrunt-discovery-filter`, or `terragrunt-strict-experiments`).
- **Repository artifact creation, modification, or validation in a task domain** (e.g., "add a new config block type to the codebase") → this skill plus the applicable task skill(s).
- **Generic language task not grounded in this repository** (e.g., "how to write Go tests") → no skill.

## Freshness Triggers

Stale when `main.go`, `internal/cli/app.go`, `internal/cli/commands/commands.go`, `internal/clihelper/`, `internal/errors/`, `test/helpers/`, `Makefile`, `.golangci.yml`, `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `mise.toml`, or `docs/src/content/docs/05-community/01-contributing.mdx` changes at the tracked commit.
