# Contue

Official Contue plugin for AI coding agents and chat hosts.

The `contue-cloud` plugin connects your agent to Contue's online MCP at `https://getcontue.com/mcp` (streamable HTTP + OAuth) and ships the Contue protocol skill, so conclusions from your conversations are recorded on Contue issues.

## Install

**Claude Code**

```
/plugin install contue-cloud --marketplace GetContue/contue
```

Or add the marketplace first, then install:

```
/plugin marketplace add GetContue/contue
/plugin install contue-cloud@getcontue
```

**Codex**

```
codex plugin marketplace add GetContue/contue
codex plugin add contue-cloud@getcontue
```

**Cursor**

Add this repository as a plugin source, then install `contue-cloud`.

After installing, the first Contue tool call opens Contue's authorize page: sign in and choose read/write or read-only access.

If you already added `https://getcontue.com/mcp` as a custom connector, remove it after installing the plugin, or you will see the same tools twice.

## What's in the package

- `plugins/contue-cloud/mcp.json`, `.claude-plugin/plugin.json` — the online MCP connection
- `plugins/contue-cloud/skills/contue-cloud/` — Contue protocol skill
- `plugins/contue-cloud/skills/contue-screenshots/` — skill for attaching screenshots to issues
- Manifests for Claude Code, Codex and Cursor, plus marketplace files at the repository root

This repository only contains the open plugin package (MIT). It is updated with each Contue release.

## Pricing

The plugin is free. Contue online includes a free storage allowance; usage beyond that is billed on [getcontue.com](https://getcontue.com/pricing). See [privacy](https://getcontue.com/privacy) and [terms](https://getcontue.com/terms).

## Docs

- Docs: https://getcontue.com/docs
- MCP endpoint: https://getcontue.com/mcp
