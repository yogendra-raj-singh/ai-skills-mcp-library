---
type: mcp
category: Search & Browsing
name: keenableai/keenable-mcp
repo: keenableai/keenable-mcp
official: true
source: https://github.com/keenableai/keenable-mcp
tags: [mcp, search-browsing]
---

# keenableai/keenable-mcp

> [!info] Small context
> Live web search and clean Markdown page fetching over the Keenable web index.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [keenableai/keenable-mcp](https://github.com/keenableai/keenable-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Live web search and clean Markdown page fetching over the Keenable web index.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "keenableai - keenable-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
