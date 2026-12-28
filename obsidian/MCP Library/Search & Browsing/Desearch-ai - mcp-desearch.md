---
type: mcp
category: Search & Browsing
name: Desearch-ai/mcp-desearch
repo: Desearch-ai/mcp-desearch
official: true
source: https://github.com/Desearch-ai/mcp-desearch
tags: [mcp, search-browsing]
---

# Desearch-ai/mcp-desearch

> [!info] Small context
> AI search, X search and web search for AI agents.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [Desearch-ai/mcp-desearch](https://github.com/Desearch-ai/mcp-desearch)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
AI search, X search and web search for AI agents.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "desearch-ai - mcp-desearch": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
