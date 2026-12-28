---
type: mcp
category: Search & Browsing
name: Pearch-ai/mcp_pearch
repo: Pearch-ai/mcp_pearch
official: true
source: https://github.com/Pearch-ai/mcp_pearch
tags: [mcp, search-browsing]
---

# Pearch-ai/mcp_pearch

> [!info] Small context
> People search engine for talent discovery.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [Pearch-ai/mcp_pearch](https://github.com/Pearch-ai/mcp_pearch)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
People search engine for talent discovery.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pearch-ai - mcp_pearch": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
