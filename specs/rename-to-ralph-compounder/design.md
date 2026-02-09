---
spec: rename-to-ralph-compounder
phase: design
created: 2026-02-09
generated: auto
---

# Design: rename-to-ralph-compounder

## Overview

Pure rename operation: `git mv` the plugin directory, then find-and-replace `compound-engineering` with `ralph-compounder` across config, source, tests, CI, and docs. No architectural changes. Preserves env var name `COMPOUND_PLUGIN_GITHUB_SOURCE` and historical CHANGELOG links.

## Architecture

No architectural changes. The rename affects string literals only.

```mermaid
graph TB
    A[git mv directory] --> B[Config JSON files]
    B --> C[TypeScript source]
    C --> D[Test files]
    D --> E[CI workflow]
    E --> F[Plugin content]
    F --> G[Documentation]
    G --> H[Validation]
```

## Components

### Component A: Directory Rename
**Purpose**: Move plugin directory to new name
**Responsibilities**:
- `git mv plugins/compound-engineering plugins/ralph-compounder`
- Must happen first since all subsequent edits target files in new path

### Component B: Config Files
**Purpose**: Update JSON metadata files that define plugin identity
**Responsibilities**:
- `.claude-plugin/marketplace.json`: name, tags, source path, homepage
- `plugins/ralph-compounder/.claude-plugin/plugin.json`: name, repository, keywords

### Component C: TypeScript Source
**Purpose**: Update CLI binary name and default GitHub URL
**Responsibilities**:
- `package.json`: name (`@every-env/ralph-compounder`), bin key (`ralph-compounder`)
- `src/index.ts`: meta.name
- `src/commands/install.ts`: default GitHub URL (NOT the env var name)
- `src/targets/codex.ts`: generated-by comment string

### Component D: Test Files
**Purpose**: Update path strings and assertions to match new name
**Responsibilities**:
- `tests/hook-scripts.test.ts`: path construction string
- `tests/command-validation.test.ts`: path construction string + removed tool regex
- `tests/cli.test.ts`: output assertion strings + fixture path in GitHub test
- `tests/fixtures/sample-plugin/.claude-plugin/plugin.json`: name, repository, keyword

### Component E: CI Workflow
**Purpose**: Update GitHub Actions watch/artifact paths
**Responsibilities**:
- `.github/workflows/deploy-docs.yml`: paths trigger and upload artifact path

### Component F: Plugin Content
**Purpose**: Update functional references in plugin files
**Responsibilities**:
- `hooks/hooks.json`: description string
- `commands/deepen-plan.md`: MCP tool name patterns, plugin cache paths
- `commands/report-bug.md`: GitHub repo refs, labels, issue title prefix
- `commands/workflows/work.md`: badge URL
- `README.md`: install command
- `CHANGELOG.md`: heading only (leave historical PR links)

### Component G: Documentation
**Purpose**: Update user-facing documentation
**Responsibilities**:
- Root `README.md`: badge URLs, install commands, links
- Root `CLAUDE.md`: ~20 path/name references
- Plugin `CLAUDE.md`: path references (if any)
- `docs/index.html`: GitHub URLs, install commands
- `docs/pages/getting-started.html`: marketplace URL, install command
- `docs/pages/changelog.html`: repo references

## Data Flow

1. `git mv` renames directory (tracked by git)
2. Edit config JSONs in new directory path
3. Edit TypeScript source files
4. Edit test files and fixtures
5. Edit CI workflow YAML
6. Edit plugin markdown/JSON content
7. Edit documentation HTML/MD
8. Validate: `bun test` + `jq` + `grep` for stale refs

## Technical Decisions

| Decision | Options | Choice | Rationale |
|----------|---------|--------|-----------|
| Rename scope | All files vs functional only | Functional + docs (skip specs/plans) | Historical records preserved |
| CHANGELOG links | Update vs leave | Leave as-is | GitHub redirects handle old URLs |
| Env var name | Rename vs keep | Keep `COMPOUND_PLUGIN_GITHUB_SOURCE` | External interface, breaking change |
| Package name | `ralph-compounder` vs `compound-plugin` | `@every-env/ralph-compounder` | Consistent with plugin name |
| CLI binary | Keep `compound-plugin` vs rename | `ralph-compounder` | Brand consistency |
| GitHub URL in install.ts | Keep old vs update | Update to `EveryInc/ralph-compounder` | Will match after upstream rename |

## File Structure

| File | Action | Purpose |
|------|--------|---------|
| `plugins/compound-engineering/` | git mv to `plugins/ralph-compounder/` | Directory rename |
| `.claude-plugin/marketplace.json` | Modify | Plugin name, tags, source path |
| `plugins/ralph-compounder/.claude-plugin/plugin.json` | Modify | Plugin name, repo, keywords |
| `package.json` | Modify | Package name, bin key |
| `src/index.ts` | Modify | CLI meta name |
| `src/commands/install.ts` | Modify | Default GitHub URL |
| `src/targets/codex.ts` | Modify | Generated-by comment |
| `tests/hook-scripts.test.ts` | Modify | Path string |
| `tests/command-validation.test.ts` | Modify | Path string, regex |
| `tests/cli.test.ts` | Modify | Assertions, fixture path |
| `tests/fixtures/sample-plugin/.claude-plugin/plugin.json` | Modify | Fixture name, repo, keyword |
| `.github/workflows/deploy-docs.yml` | Modify | Watch/artifact paths |
| `plugins/ralph-compounder/hooks/hooks.json` | Modify | Description |
| `plugins/ralph-compounder/commands/deepen-plan.md` | Modify | MCP tool names, cache paths |
| `plugins/ralph-compounder/commands/report-bug.md` | Modify | Repo refs, labels |
| `plugins/ralph-compounder/commands/workflows/work.md` | Modify | Badge URL |
| `plugins/ralph-compounder/README.md` | Modify | Install command |
| `plugins/ralph-compounder/CHANGELOG.md` | Modify | Heading only |
| `README.md` (root) | Modify | Badge, install, links |
| `CLAUDE.md` (root) | Modify | ~20 references |
| `docs/index.html` | Modify | URLs, install commands |
| `docs/pages/getting-started.html` | Modify | Install commands |
| `docs/pages/changelog.html` | Modify | Repo references |

## Error Handling

| Error | Handling | User Impact |
|-------|----------|-------------|
| Missed reference | grep validation catches stale strings | Test failure or broken link |
| Invalid JSON after edit | jq validation catches parse errors | Plugin won't load |
| Test path mismatch | bun test catches immediately | CI failure |
| Broken badge URL | Manual verification | Display issue only |

## Existing Patterns to Follow

- **JSON editing**: Keep existing formatting (2-space indent per `.claude-plugin/plugin.json`)
- **Test path construction**: Follow `path.join(import.meta.dir, "..", "plugins", ...)` pattern (see `tests/hook-scripts.test.ts:4-11`)
- **CLI output format**: `Installed <name>` string in `install.ts:93` must match test assertions
- **Conventional commits**: `refactor(rename):` prefix for this type of change
