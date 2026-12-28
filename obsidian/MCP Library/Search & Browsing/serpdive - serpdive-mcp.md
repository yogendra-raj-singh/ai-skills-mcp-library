---
type: mcp
category: Search & Browsing
name: serpdive/serpdive-mcp
repo: serpdive/serpdive-mcp
official: true
source: https://github.com/serpdive/serpdive-mcp
tags: [mcp, search-browsing]
---

# serpdive/serpdive-mcp

> [!info] Small context
> Web search returning extracted page content (URL, title, date, text) instead of links, with automatic localization and an optional synthesized answer.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [serpdive/serpdive-mcp](https://github.com/serpdive/serpdive-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Web search returning extracted page content (URL, title, date, text) instead of links, with automatic localization and an optional synthesized answer.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "serpdive - serpdive-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
