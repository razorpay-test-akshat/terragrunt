---
name: terragrunt-discovery-filter
description: >
  Use Terragrunt's discovery and filter system to find and target units and stacks.
  Covers the filesystem, parse, graph, and relationship discovery phases;
  filter query syntax (name, path, type, external, negation, intersection,
  git-based, dependency traversal); and the find/list commands.
  Triggers on: "how does discovery work", "write a filter expression",
  "find units by name", "list stacks with a filter", "use the --filter flag",
  "filter by type or path", "git-based filtering", "dependency traversal filter".
  Does not trigger on: writing terragrunt.hcl files (use terragrunt-configuration),
  strict controls or experiments (use terragrunt-strict-experiments),
  repository contributor tasks (use terragrunt-development).
---

# Terragrunt Discovery and Filter

## Activation

When this skill is active, output:

```
USING terragrunt-discovery-filter SKILL — <current action>
```

When composed with the development companion:

```
USING terragrunt-development terragrunt-discovery-filter SKILLS — <current action>
```

## Scope

Understanding and using Terragrunt's unit/stack discovery and filtering system:

- The multi-phase discovery process (filesystem, parse, graph, relationship)
- Filter query syntax for the `--filter` flag
- The `find` and `list` commands
- Component model (Unit, Stack, External, Reading, Origin)

### Exclusions

- Writing HCL configuration files → `terragrunt-configuration`
- Strict controls and experiment registration → `terragrunt-strict-experiments`
- Repository code changes, CI, testing conventions → `terragrunt-development`

## Inputs

- The directory to discover units/stacks in
- The filter expression or criteria for targeting
- The desired output format (text, JSON, tree)

## Workflow

### 1. Understand the discovery phases

Terragrunt discovers components in four ordered phases. Reference: `internal/discovery/discovery.go:Discovery.Discover`

| Phase | Purpose | Trigger |
|---|---|---|
| Filesystem | Scan directories for `terragrunt.hcl` files | Always runs |
| Parse | Parse HCL configs to extract metadata (type, attributes) | Runs when filters require parse-level data (e.g., `type=`, `reading=`) |
| Graph | Build dependency graph and traverse relationships | Runs when graph filters are present (e.g., `...`, dependent traversal) |
| Relationship | Discover additional components through include/dependency relationships | Runs when `discoverRelationships` is enabled |

### 2. Understand the component model

Discovered components are either Units or Stacks. Reference: `internal/component/component.go:Component`

| Property | Description |
|---|---|
| `Kind()` | `unit` or `stack` |
| `Path()` | Filesystem path to the component |
| `External()` | Whether the component is outside the working directory |
| `Reading()` | Files this component reads (via `include` or `mark_as_read()`) |
| `Sources()` | Source URLs for the component |
| `ConfigFile()` | Path to the HCL config file |
| `Origin()` | How the component was discovered (worktree, graph, path, relationship) |
| `Dependencies()` | Components this one depends on |
| `Dependents()` | Components that depend on this one |

Reference: `internal/component/component.go:Origin` (OriginWorktreeDiscovery, OriginGraphDiscovery, OriginPathDiscovery, OriginRelationshipDiscovery)

### 3. Write filter expressions

The `--filter` flag accepts a query syntax parsed into an AST. Reference: `internal/filter/filter.go:Parse`, `internal/filter/parser.go:Parser`, `internal/filter/ast.go`

| Syntax | Meaning | Example |
|---|---|---|
| `name=pattern` | Match by directory name (glob) | `name=vpc*` |
| `path=pattern` | Match by filesystem path (glob, relative, absolute) | `path=network/*` |
| `type=unit` | Match units only | `type=unit` |
| `type=stack` | Match stacks only | `type=stack` |
| `external=true` | Match external dependencies only | `external=true` |
| `external=false` | Match local components only | `external=false` |
| `!filter` | Negate a filter | `!type=stack` |
| `filter1\|filter2` | Intersect results (both must match) | `name=vpc*\|type=unit` |
| `{unit}...` | Dependency traversal: include the unit and its dependencies | `{vpc}...` |
| `...{unit}` | Dependent traversal: include the unit and its dependents | `...{vpc}` |
| `[ref...ref]` | Git-based filtering across refs | `[main...feature]` |

### 4. Understand filter combination semantics

Multiple `--filter` flags are **unioned** (OR semantics). Filters within a single expression separated by `|` are **intersected** (AND semantics).

Reference: `internal/filter/filters.go:Filters` (union semantics), `internal/filter/filters.go:ParseFilterQueries`

```
# Union: matches units named "vpc*" OR units in "network/" path
terragrunt run --all --filter='name=vpc*' --filter='path=network/*' -- plan

# Intersection: matches units named "vpc*" AND in "network/" path
terragrunt run --all --filter='name=vpc*|path=network/*' -- plan
```

### 5. Use the find command

The `find` command discovers and lists units/stacks. Reference: `internal/cli/commands/find/find.go:Run`

Key options:
- `--format=json` — JSON output for programmatic use
- `--hidden` — include hidden directories
- `--sort=alpha` — alphabetical sort
- `--sort=dag` — DAG-based sort (dependency order)
- `--dependencies` — show dependency information
- `--filter` — apply filter expressions
- `--exclude` — exclude units via exclude block patterns

### 6. Use the list command

The `list` command lists discovered components with formatting. Reference: `internal/cli/commands/list/list.go:Run`

Key options:
- `--format=tree` — tree view
- `--format=long` — long format with details
- `--sort=alpha` / `--sort=dag` — sort options
- `--group-by=fs` — group by filesystem structure
- `--group-by=dag` — group by DAG structure
- `--hidden` — include hidden directories
- `--filter` — apply filter expressions

### 7. Use git-based filtering

Git-based filtering creates worktrees for different refs and discovers components across them. Reference: `internal/worktrees/` (worktree management), `internal/filter/` (git filter parsing)

```
# Find units changed between main and a feature branch
terragrunt find --filter='[main...feature-branch]'
```

## Validation

- Run `terragrunt find --working-dir <dir>` to see all discovered components.
- Run `terragrunt find --filter='<expression>' --working-dir <dir>` to test a filter.
- Run `terragrunt list --format=tree --working-dir <dir>` to visualize the component tree.
- Run `terragrunt dag graph --working-dir <dir>` to visualize the dependency graph.

## Failure Handling

- If no components are discovered, ensure `terragrunt.hcl` files exist in subdirectories.
- If filter parse errors occur, check the filter syntax. Use `terragrunt find --filter='<expr>'` to test.
- If git-based filtering fails, ensure the working directory is a Git repository.
- If external dependencies are missing, check that `external=true` is not filtering them out (external dependencies are excluded by default).

## Source Index

| Anchor | Relevance |
|---|---|
| `internal/discovery/discovery.go:Discovery.Discover` | Main discovery entry point |
| `internal/discovery/discovery.go:Discovery.runFilesystemPhase` | Filesystem scan phase |
| `internal/discovery/discovery.go:Discovery.runParsePhase` | HCL parse phase |
| `internal/discovery/discovery.go:Discovery.runGraphPhase` | Dependency graph phase |
| `internal/discovery/discovery.go:Discovery.runRelationshipPhase` | Relationship traversal phase |
| `internal/component/component.go:Component` | Component interface (Unit/Stack) |
| `internal/component/component.go:Origin` | Discovery origin types |
| `internal/component/component.go:Kind` | Component kind (unit/stack) |
| `internal/filter/filter.go:Filter` | Filter struct and Parse function |
| `internal/filter/filters.go:Filters` | Multiple filters with union semantics |
| `internal/filter/filters.go:ParseFilterQueries` | Parse multiple filter strings |
| `internal/filter/parser.go:Parser` | Filter query parser |
| `internal/filter/ast.go` | Filter AST expression types |
| `internal/filter/evaluator.go` | Filter evaluation logic |
| `internal/filter/classifier.go:Classifier` | Classifies filters by phase requirements |
| `internal/cli/commands/find/find.go:Run` | Find command implementation |
| `internal/cli/commands/list/list.go:Run` | List command implementation |
| `internal/worktrees/` | Git worktree management for git-based filters |

## Composition

- **Same-layer exclusions**: `terragrunt-configuration`, `terragrunt-strict-experiments`. A focused discovery/filter prompt selects only this skill.
- **Cross-layer companion**: `terragrunt-development`. When creating, modifying, or validating discovery/filter source code in the repository, both skills may co-trigger. Explanation or diagnosis of discovery behavior selects only this skill.

## Freshness Triggers

Stale when `internal/discovery/discovery.go`, `internal/filter/filter.go`, `internal/filter/filters.go`, `internal/filter/parser.go`, `internal/filter/ast.go`, `internal/component/component.go`, `internal/cli/commands/find/find.go`, `internal/cli/commands/list/list.go`, or `internal/worktrees/` changes at the tracked commit.
