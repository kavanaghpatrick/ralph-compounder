---
spec: rename-to-ralph-compounder
phase: requirements
created: 2026-02-09
generated: auto
---

# Requirements: rename-to-ralph-compounder

## Summary

Rename all references from "compound-engineering" to "ralph-compounder" across the codebase to establish distinct branding before Anthropic Plugin Directory submission. Directory rename + string replacements in config, source, tests, CI, docs.

## User Stories

### US-1: Plugin installs under new name
As a developer, I want to install the plugin via `claude /plugin install ralph-compounder` so that the brand is distinct and discoverable.

**Acceptance Criteria**:
- AC-1.1: `marketplace.json` plugin name is `ralph-compounder`
- AC-1.2: `plugin.json` name is `ralph-compounder`
- AC-1.3: Plugin source path is `./plugins/ralph-compounder`
- AC-1.4: `package.json` name is `@every-env/ralph-compounder` and bin is `ralph-compounder`

### US-2: CLI binary reflects new name
As a developer using the CLI tool, I want the binary named `ralph-compounder` so the brand is consistent.

**Acceptance Criteria**:
- AC-2.1: `src/index.ts` meta.name is `ralph-compounder`
- AC-2.2: `package.json` bin key is `ralph-compounder`

### US-3: Default GitHub source points to new repo
As a developer running `install <plugin>`, I want the default GitHub clone URL to reference `ralph-compounder` so remote installs work.

**Acceptance Criteria**:
- AC-3.1: `src/commands/install.ts` default URL is `https://github.com/EveryInc/ralph-compounder`
- AC-3.2: `COMPOUND_PLUGIN_GITHUB_SOURCE` env var name is unchanged

### US-4: Tests pass with new name
As a contributor, I want all tests to pass after the rename so CI stays green.

**Acceptance Criteria**:
- AC-4.1: All path strings in test files reference `ralph-compounder`
- AC-4.2: Test fixture plugin.json reflects new name
- AC-4.3: CLI output assertions match new name
- AC-4.4: `bun test` passes (60+ tests)

### US-5: Documentation reflects new brand
As a user reading docs, I want all installation instructions, URLs, and references to use the new name.

**Acceptance Criteria**:
- AC-5.1: Root README install commands use `ralph-compounder`
- AC-5.2: Docs site HTML pages reference `ralph-compounder`
- AC-5.3: Plugin README install command uses `ralph-compounder`
- AC-5.4: CLAUDE.md references updated

## Functional Requirements

| ID | Requirement | Priority | Source |
|----|-------------|----------|--------|
| FR-1 | Rename plugin directory from `plugins/compound-engineering` to `plugins/ralph-compounder` | Must | US-1 |
| FR-2 | Update `marketplace.json` plugin name, tags, source path | Must | US-1 |
| FR-3 | Update `plugin.json` name, repository, keywords | Must | US-1 |
| FR-4 | Update `package.json` name and bin key | Must | US-1, US-2 |
| FR-5 | Update `src/index.ts` CLI meta name | Must | US-2 |
| FR-6 | Update `src/commands/install.ts` default GitHub URL | Must | US-3 |
| FR-7 | Update `src/targets/codex.ts` generated-by comment | Should | US-2 |
| FR-8 | Update all test file path strings and assertions | Must | US-4 |
| FR-9 | Update test fixture plugin.json | Must | US-4 |
| FR-10 | Update CI workflow watch/checkout paths | Must | US-4 |
| FR-11 | Update plugin content files (hooks.json, commands, README, CHANGELOG heading) | Must | US-5 |
| FR-12 | Update root README, CLAUDE.md, docs HTML | Should | US-5 |

## Non-Functional Requirements

| ID | Requirement | Category |
|----|-------------|----------|
| NFR-1 | Zero stale `plugins/compound-engineering` references in functional code (.ts, .json, .yml) | Correctness |
| NFR-2 | All JSON configs remain valid (parseable by jq) | Correctness |
| NFR-3 | CHANGELOG historical PR links remain unchanged | Compatibility |
| NFR-4 | specs/, ai/, plans/ directories remain unchanged | Compatibility |
| NFR-5 | COMPOUND_PLUGIN_GITHUB_SOURCE env var name unchanged | Compatibility |

## Out of Scope

- GitHub repo rename (requires ADMIN on upstream EveryInc org)
- Git remote URL updates (deferred until repo rename happens)
- Updating historical records in specs/, ai/, plans/
- Changing the COMPOUND_PLUGIN_GITHUB_SOURCE env var name

## Dependencies

- Branch `feat/rename-to-ralph-compounder` already exists and is checked out
- jq fixes to hook scripts already committed on this branch
- bun available at `/Users/patrickkavanagh/.bun/bin/bun` for test validation
