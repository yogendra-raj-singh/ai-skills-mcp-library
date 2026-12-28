---
type: mcp
category: Search & Browsing
name: kagisearch/kagimcp
repo: kagisearch/kagimcp
official: false
source: https://github.com/kagisearch/kagimcp
tags: [mcp, search-browsing]
---

# kagisearch/kagimcp

> [!info] Small context
> Search the web with Kagi Search.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [kagisearch/kagimcp](https://github.com/kagisearch/kagimcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search the web with Kagi Search.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kagisearch - kagimcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
