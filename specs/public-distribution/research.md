---
spec: public-distribution
phase: research
created: 2026-02-09
---

# Research: Public Distribution of compound-engineering Plugin

## Executive Summary

There are **7 viable distribution channels** for the compound-engineering plugin, ranging from self-hosted GitHub marketplace (already partially in place) to Anthropic's official curated directory. The most impactful path combines: (1) making the GitHub repo public and promoting it as a self-hosted marketplace, (2) submitting to the official `claude-plugins-official` directory via Anthropic's Google Form, and (3) listing the MCP servers separately on the official MCP Registry. npm-based plugin distribution exists in concept but is **not yet fully implemented** in Claude Code.

---

## Channel 1: Anthropic Official Plugin Directory (claude-plugins-official)

### How It Works

Anthropic maintains [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) -- a curated GitHub repo that ships automatically with every Claude Code installation. Users see these plugins in `/plugin > Discover` without adding any marketplace. As of late 2025, it contains ~36 plugins across LSP integrations, external service connectors, and development workflows.

### Submission Process

- Submit via the **[Plugin Directory Submission Form](https://clau.de/plugin-directory-submission)** (redirects to a Google Form at `forms.gle/rDSt7kudt7G9MrKB7`)
- External plugins land in `/external_plugins/` directory (separate from Anthropic-internal `/plugins/`)
- Plugins that pass review get an **"Anthropic Verified"** badge

### Requirements

| Requirement | Details |
|-------------|---------|
| Quality standards | Functional, well-documented, tested |
| Security review | No malicious code, safe MCP servers |
| Plugin structure | Standard `.claude-plugin/plugin.json`, proper directories |
| Documentation | Comprehensive README with usage examples |
| Trust transparency | Clear about external tools/servers used |

### Effort & Timeline

- **Effort**: Low (form submission + waiting)
- **Timeline**: Unknown. Anthropic warns "due to interest we cannot promise acceptance or individual response"
- **Risk**: Medium -- no guaranteed acceptance

### Concrete Steps

1. Ensure repo is public (or prepare to make it public)
2. Fill out the [submission form](https://clau.de/plugin-directory-submission)
3. Provide: plugin name, description, GitHub URL, author info, category
4. Wait for Anthropic review

### Source

- [claude-plugins-official repo](https://github.com/anthropics/claude-plugins-official)
- [Discover plugins docs](https://code.claude.com/docs/en/discover-plugins)

---

## Channel 2: Self-Hosted GitHub Marketplace (Current Approach)

### How It Works

Any public GitHub repo with a `.claude-plugin/marketplace.json` file can serve as a plugin marketplace. Users add it with:

```
/plugin marketplace add EveryInc/compound-engineering-plugin
```

Then install individual plugins:

```
/plugin install compound-engineering@every-marketplace
```

### Current State

The repo already has the correct structure:
- `.claude-plugin/marketplace.json` exists with proper schema
- Plugin at `./plugins/compound-engineering` with valid `plugin.json`
- Second plugin `coding-tutor` also included
- Currently a **private** repo at `EveryInc/compound-engineering-plugin`

### What's Needed to Go Public

| Action | Status |
|--------|--------|
| Make repo public on GitHub | Required |
| Verify marketplace.json schema validity | Done (valid) |
| Ensure no secrets/credentials in repo | Verify needed |
| Documentation site at `/docs` | Already exists |
| README with installation instructions | Exists |

### Distribution Mechanics

- **GitHub repos**: `/plugin marketplace add owner/repo`
- **Any Git host**: `/plugin marketplace add https://gitlab.com/company/plugins.git`
- **Specific branch/tag**: Append `#ref` (e.g., `owner/repo#v2.0`)
- **Auto-updates**: Can be enabled per-marketplace; third-party disabled by default

### Team Distribution

Teams can auto-prompt marketplace installation by adding to `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "every-marketplace": {
      "source": {
        "source": "github",
        "repo": "EveryInc/compound-engineering-plugin"
      }
    }
  },
  "enabledPlugins": {
    "compound-engineering@every-marketplace": true
  }
}
```

### Effort & Timeline

- **Effort**: Minimal (flip repo to public)
- **Timeline**: Immediate
- **Risk**: Low

### Source

- [Plugin marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces)
- [Discover plugins docs](https://code.claude.com/docs/en/discover-plugins)

---

## Channel 3: Official MCP Registry (registry.modelcontextprotocol.io)

### How It Works

The [official MCP Registry](https://registry.modelcontextprotocol.io/) launched in preview September 2025. It's the canonical directory for discovering MCP servers, usable across Claude Code, Claude Desktop, and other MCP clients. The compound-engineering plugin includes 2 MCP servers (Playwright, Context7) -- but **only custom/self-hosted MCP servers would be relevant** for this listing, not third-party servers you merely configure.

### Registration Process

1. Install the publisher CLI:
   ```bash
   brew install mcp-publisher
   ```
2. Initialize config:
   ```bash
   mcp-publisher init
   ```
   This generates a `server.json` with auto-detected values.
3. Choose namespace:
   - `io.github.EveryInc/compound-mcp` -- requires GitHub auth
   - `com.every.to/compound-mcp` -- requires DNS verification of `every.to`
4. Authenticate:
   ```bash
   mcp-publisher login github    # For io.github namespace
   mcp-publisher login dns --domain every.to  # For domain namespace
   ```
5. Publish:
   ```bash
   mcp-publisher publish
   ```

### server.json Requirements

| Field | Description |
|-------|-------------|
| `$schema` | `https://static.modelcontextprotocol.io/schemas/2025-10-17/server.schema.json` |
| Name | Unique identifier like `io.github.EveryInc/compound-mcp` |
| Packages | Where to download (npm, pypi, docker) |
| Runtime | How to execute (args, env vars) |
| Metadata | Description, capabilities, version |

### Applicability

The compound-engineering plugin uses:
- **Context7** (remote HTTP MCP server at `mcp.context7.com`) -- already listed separately
- **Playwright** -- the `@anthropic-ai/claude-code` or `@anthropic-ai/mcp-server-playwright` package

Neither of these are custom servers owned by the plugin. This channel is **only relevant if you build custom MCP servers** for the plugin in the future.

### Effort & Timeline

- **Effort**: N/A for current servers (they're third-party)
- **Timeline**: ~1 hour if building custom MCP servers
- **Risk**: Low

### Source

- [MCP Registry repo](https://github.com/modelcontextprotocol/registry)
- [Publishing guide](https://modelcontextprotocol.info/tools/registry/publishing/)
- [Registry API docs](https://registry.modelcontextprotocol.io/docs)

---

## Channel 4: Anthropic Connectors Directory (claude.com/connectors)

### How It Works

The [Connectors Directory](https://claude.com/connectors) showcases MCP servers that work with Claude across **all platforms** -- Claude.ai web, Claude Desktop, mobile apps, Claude Code, and API. This is separate from the plugin system; it's specifically for remote MCP servers.

### Requirements (Strict)

| Requirement | Details |
|-------------|---------|
| GA status | Must NOT be beta/alpha/development |
| OAuth 2.0 | Required if authentication needed |
| Safety annotations | Every tool needs `readOnlyHint` or `destructiveHint` |
| Streamable HTTP | Required transport (not SSE) |
| HTTPS/TLS | Valid certificates required |
| Test account | With sample data, must stay active post-review |
| Documentation | Min 3 working examples, privacy policy, support contact |
| IP allowlisting | Must allowlist Claude's IPs |
| Token limit | Max 25,000 tokens per tool result |

### Submission

Submit via the [MCP Directory Server Review Form](https://docs.google.com/forms/d/e/1FAIpQLSeafJF2NDI7oYx1r8o0ycivCSVLNq92Mpc1FPxMKSw1CzDkqA/viewform).

### Applicability

This channel is for **standalone MCP servers**, not plugin bundles. The compound-engineering plugin's MCP servers (Playwright, Context7) are third-party servers it configures, not servers the plugin owns. This channel is **not directly applicable** unless you create a standalone remote MCP server.

### Source

- [Connectors Directory FAQ](https://support.claude.com/en/articles/11596036-anthropic-connectors-directory-faq)
- [Remote MCP Server Submission Guide](https://support.claude.com/en/articles/12922490-remote-mcp-server-submission-guide)

---

## Channel 5: npm / Package Registry Distribution

### Current State: NOT FULLY IMPLEMENTED

The Claude Code plugin marketplace docs mention npm as a source type, but with an explicit warning:

> "Plugin 'x' uses npm source which is not yet fully implemented: use github or local path sources instead."

The marketplace.json schema supports an npm source object, but Claude Code cannot currently resolve it.

### What Exists

- The compound-engineering repo already has `package.json` with `"private": false` and `publishConfig.access: "public"` under `@every-env/compound-plugin`
- This package appears to be a CLI tool for the plugin, not the plugin distribution itself
- No convention exists yet for distributing Claude Code plugins via npm

### Future Possibility

When npm source support is implemented, a marketplace.json entry would look like:

```json
{
  "name": "compound-engineering",
  "source": {
    "source": "npm",
    "package": "@every-env/compound-engineering"
  }
}
```

### Recommendation

- **Do not invest in npm distribution** for the plugin itself at this time
- **Monitor** Claude Code release notes for npm source implementation
- The existing npm package (`@every-env/compound-plugin`) can serve as a companion CLI tool

### Source

- [Plugin marketplace docs - Troubleshooting section](https://code.claude.com/docs/en/plugin-marketplaces)
- [Claude Code plugins README](https://github.com/anthropics/claude-code/blob/main/plugins/README.md)

---

## Channel 6: Community Directories & Awesome Lists

### Major Community Resources

| Directory | URL | Type | How to Submit |
|-----------|-----|------|---------------|
| awesome-claude-code-plugins | [ccplugins/awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins) | Curated list | PR |
| awesome-claude-code | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Skills, hooks, plugins | PR |
| awesome-claude-plugins | [ComposioHQ/awesome-claude-plugins](https://github.com/ComposioHQ/awesome-claude-plugins) | Production-ready plugins | PR |
| awesome-claude-plugins | [GiladShoham/awesome-claude-plugins](https://github.com/GiladShoham/awesome-claude-plugins) | Curated plugin list | PR |
| Claude Plugin Hub | [claudepluginhub.com](https://www.claudepluginhub.com/) | Web directory | Submit listing |
| claude-plugins.dev | [claude-plugins.dev](https://claude-plugins.dev/) | Registry with CLI | Index submission |
| Awesome Claude | [awesomeclaude.ai](https://awesomeclaude.ai/) | Visual directory | Submit |
| claudemarketplaces.com | [claudemarketplaces.com](https://claudemarketplaces.com/) | Marketplace aggregator | Listed automatically? |
| claudecodemarketplace.com | [claudecodemarketplace.com](https://claudecodemarketplace.com/) | Plugin directory | Submit |

### Community CLI Tools

The [claude-plugins](https://github.com/Kamalnrf/claude-plugins) project provides a CLI that indexes public plugins:

```bash
npx claude-plugins install @EveryInc/compound-engineering-plugin/compound-engineering
npx claude-plugins search compound
```

This tool auto-indexes public GitHub repos with `.claude-plugin/` directories.

### Effort & Timeline

- **Effort**: Low per directory (write a PR description, submit)
- **Timeline**: Hours to days per submission
- **Risk**: Very low

### Concrete Steps

1. Make repo public
2. Submit PRs to top 4-5 awesome lists
3. Ensure the repo is indexed by claude-plugins.dev
4. Submit to web-based directories

---

## Channel 7: Community-Run Plugin Marketplaces

### How It Works

Several developers have created their own marketplace repos that aggregate plugins from multiple sources. Getting your plugin included in these means exposure to their users.

| Marketplace | Maintainer | Stars | How to Include |
|-------------|-----------|-------|----------------|
| [cc-marketplace](https://github.com/ananddtyagi/cc-marketplace) | ananddtyagi | Community | PR to add plugin entry |
| [claude-code-marketplace](https://github.com/DustyWalker/claude-code-marketplace) | DustyWalker | Community | PR |
| [claude-tools](https://paddo.dev/blog/claude-tools-plugin-marketplace/) | paddo | Community | PR |
| [claude-code-plugin-template](https://github.com/ivan-magda/claude-code-plugin-template) | ivan-magda | Template repo | Fork/reference |

These marketplaces can reference your plugin via GitHub source in their marketplace.json:

```json
{
  "name": "compound-engineering",
  "source": {
    "source": "github",
    "repo": "EveryInc/compound-engineering-plugin",
    "ref": "main"
  }
}
```

### Effort & Timeline

- **Effort**: Low (PR per marketplace)
- **Timeline**: Days (PR review)
- **Risk**: Very low

---

## Feasibility Assessment

| Channel | Viability | Effort | Impact | Priority |
|---------|-----------|--------|--------|----------|
| 1. Official Anthropic Directory | High | Low | Very High | **P0** |
| 2. Self-Hosted GitHub Marketplace | High | Minimal | High | **P0** |
| 3. MCP Registry | N/A (no custom servers) | N/A | Low | P3 |
| 4. Connectors Directory | N/A (no custom servers) | N/A | Low | P3 |
| 5. npm Distribution | Low (not implemented) | N/A | Medium | P3 (wait) |
| 6. Community Directories | High | Low | Medium | **P1** |
| 7. Community Marketplaces | High | Low | Medium | **P2** |

---

## Recommended Distribution Strategy

### Phase 1: Immediate (This Week)

1. **Make the repo public** at `EveryInc/compound-engineering-plugin`
   - Audit for secrets/credentials first
   - Verify LICENSE file is present (MIT -- confirmed)
2. **Submit to Anthropic's official directory** via [the form](https://clau.de/plugin-directory-submission)
   - Prepare: plugin name, description, GitHub URL, author info
   - The compound-engineering plugin is substantial (29 agents, 24 commands, 18 skills) -- strong candidate
3. **Update README** with public installation instructions:
   ```
   /plugin marketplace add EveryInc/compound-engineering-plugin
   /plugin install compound-engineering@every-marketplace
   ```

### Phase 2: First Two Weeks

4. **Submit to community awesome lists** -- target the top 5 repos listed in Channel 6
5. **Get indexed by claude-plugins.dev** -- the CLI auto-indexes public repos
6. **Submit to web directories** (ClaudePluginHub, claudecodemarketplace.com)

### Phase 3: Ongoing

7. **Monitor npm source support** in Claude Code release notes
8. **Consider building a standalone remote MCP server** if you want Connectors Directory listing
9. **Engage with community** on GitHub issues/discussions for visibility

---

## Quality Commands

| Type | Command | Source |
|------|---------|--------|
| Test | `bun test` | package.json scripts.test |
| Dev | `bun run src/index.ts` | package.json scripts.dev |
| List | `bun run src/index.ts list` | package.json scripts.list |
| Build | Not found | - |
| Lint | Not found | - |
| TypeCheck | Not found | - |

**Local CI**: `bun test`

---

## Open Questions

1. **Is the repo ready to be public?** -- Need audit for secrets, API keys, internal references
2. **What's the Anthropic review timeline?** -- No published SLA for plugin directory submissions
3. **Will npm plugin source be implemented soon?** -- Warning in docs suggests it's planned but no timeline
4. **Should compound-engineering be split into smaller plugins?** -- 29 agents + 24 commands is very large; some users may want subsets
5. **Should the marketplace name change?** -- Currently "every-marketplace"; consider something more descriptive like "compound-engineering-marketplace"

---

## Sources

- [Claude Code - Discover Plugins](https://code.claude.com/docs/en/discover-plugins)
- [Claude Code - Create and Distribute a Plugin Marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
- [Claude Code Plugins Blog Post](https://claude.com/blog/claude-code-plugins)
- [claude-plugins-official (Anthropic)](https://github.com/anthropics/claude-plugins-official)
- [Plugin Directory Submission Form](https://clau.de/plugin-directory-submission)
- [MCP Registry](https://registry.modelcontextprotocol.io/)
- [MCP Registry GitHub](https://github.com/modelcontextprotocol/registry)
- [MCP Registry Publishing Guide](https://modelcontextprotocol.info/tools/registry/publishing/)
- [Anthropic Connectors Directory FAQ](https://support.claude.com/en/articles/11596036-anthropic-connectors-directory-faq)
- [Remote MCP Server Submission Guide](https://support.claude.com/en/articles/12922490-remote-mcp-server-submission-guide)
- [claude-plugins.dev Community Registry](https://claude-plugins.dev/)
- [awesome-claude-code-plugins](https://github.com/ccplugins/awesome-claude-code-plugins)
- [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)
- [awesome-claude-plugins (Composio)](https://github.com/ComposioHQ/awesome-claude-plugins)
- [Claude Code Plugins README](https://github.com/anthropics/claude-code/blob/main/plugins/README.md)
- [cc-marketplace](https://github.com/ananddtyagi/cc-marketplace)
- [Kamalnrf/claude-plugins CLI](https://github.com/Kamalnrf/claude-plugins)
- [ClaudePluginHub](https://www.claudepluginhub.com/)
- [claudecodemarketplace.com](https://claudecodemarketplace.com/)
- [awesomeclaude.ai](https://awesomeclaude.ai/)
- [MCP server.json requirements (Glama)](https://glama.ai/blog/2026-01-24-official-mcp-registry-serverjson-requirements)
