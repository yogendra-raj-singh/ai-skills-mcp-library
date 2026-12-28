---
type: mcp
category: Search & Browsing
name: exa-labs/exa-mcp-server
repo: exa-labs/exa-mcp-server
official: true
source: https://github.com/exa-labs/exa-mcp-server
tags: [mcp, search-browsing]
---

# exa-labs/exa-mcp-server

> [!info] Small context
> Real-time web search using the Exa AI Search API.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Real-time web search using the Exa AI Search API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "exa-labs - exa-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
