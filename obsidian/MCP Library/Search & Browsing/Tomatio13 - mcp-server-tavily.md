---
type: mcp
category: Search & Browsing
name: Tomatio13/mcp-server-tavily
repo: Tomatio13/mcp-server-tavily
official: false
source: https://github.com/Tomatio13/mcp-server-tavily
tags: [mcp, search-browsing]
---

# Tomatio13/mcp-server-tavily

> [!info] Small context
> Search via the Tavily AI search API.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [Tomatio13/mcp-server-tavily](https://github.com/Tomatio13/mcp-server-tavily)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search via the Tavily AI search API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tomatio13 - mcp-server-tavily": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
