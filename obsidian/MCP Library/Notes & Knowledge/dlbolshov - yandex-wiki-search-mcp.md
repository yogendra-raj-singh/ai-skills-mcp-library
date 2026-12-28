---
type: mcp
category: Notes & Knowledge
name: dlbolshov/yandex-wiki-search-mcp
repo: dlbolshov/yandex-wiki-search-mcp
official: false
source: https://github.com/dlbolshov/yandex-wiki-search-mcp
tags: [mcp, notes-knowledge]
---

# dlbolshov/yandex-wiki-search-mcp

> [!info] Small context
> Yandex Wiki with full-text search: pages, comments, attachments and dynamic tables (grids), plus a read-only mode.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [dlbolshov/yandex-wiki-search-mcp](https://github.com/dlbolshov/yandex-wiki-search-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Yandex Wiki with full-text search: pages, comments, attachments and dynamic tables (grids), plus a read-only mode.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dlbolshov - yandex-wiki-search-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
