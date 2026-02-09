---
spec: rename-to-ralph-compounder
phase: research
created: 2026-02-09
generated: auto
---

# Research: rename-to-ralph-compounder

## Executive Summary

Renaming the plugin from "compound-engineering" to "ralph-compounder" is a straightforward find-and-replace operation across ~20 files. No architectural changes needed. The rename touches config JSON, TypeScript source, tests, CI workflows, docs, and plugin content files. Risk is low since all changes are string literal replacements with a comprehensive test suite to validate.

## Codebase Analysis

### Existing Patterns

- **Plugin name in JSON configs**: `name` field in `.claude-plugin/marketplace.json` (line 13) and `plugins/compound-engineering/.claude-plugin/plugin.json` (line 2)
- **CLI binary name**: `package.json` `bin` field maps `compound-plugin` -> `./src/index.ts` (line 7)
- **GitHub URL pattern**: `https://github.com/EveryInc/compound-engineering-plugin` used in install.ts default source (line 210), plugin.json repository, marketplace.json homepage, docs, README
- **MCP tool name pattern**: `mcp__plugin_compound-engineering_context7__*` in command files (deepen-plan.md)
- **Test path construction**: Tests build paths via `path.join(import.meta.dir, "..", "plugins", "compound-engineering", ...)` (hook-scripts.test.ts:8, command-validation.test.ts:6)
- **Removed tool regex**: `tests/command-validation.test.ts` line 10 has `/mcp__plugin_compound-engineering_pw__/`
- **Fixture plugin**: `tests/fixtures/sample-plugin/.claude-plugin/plugin.json` has `name: "compound-engineering"` for CLI output assertions
- **CI watch path**: `.github/workflows/deploy-docs.yml` triggers on `plugins/compound-engineering/docs/**`

### Dependencies

- No npm dependencies change
- `bun test` validates correctness post-rename
- `jq` validates JSON configs
- GitHub redirect handles old URLs automatically

### Constraints

- **READ-only on upstream**: Cannot rename `EveryInc/compound-engineering-plugin` repo. Skip GitHub repo rename steps.
- **COMPOUND_PLUGIN_GITHUB_SOURCE env var**: Keep the env var name unchanged (it's an external interface)
- **Historical PR links in CHANGELOG**: Leave as-is, GitHub redirects handle them
- **Specs/plans/ai directories**: Historical records, do not modify
- **Directory rename must precede file edits**: `git mv` first, then edit files in new path

## Feasibility Assessment

| Aspect | Assessment | Notes |
|--------|------------|-------|
| Technical Viability | High | Pure string replacement, no logic changes |
| Effort Estimate | S | ~20 files, all mechanical changes |
| Risk Level | Low | Comprehensive test suite catches breakage |

## Recommendations

1. Do `git mv` directory rename as very first step
2. Update JSON configs and TypeScript source next (code-breaking changes)
3. Update tests to match new paths/strings
4. Update docs/content files last (non-breaking)
5. Run `bun test` + grep validation as final check
