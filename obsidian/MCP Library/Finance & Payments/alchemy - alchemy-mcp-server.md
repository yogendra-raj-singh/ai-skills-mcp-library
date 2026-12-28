---
type: mcp
category: Finance & Payments
name: alchemy/alchemy-mcp-server
repo: alchemyplatform/alchemy-mcp-server
official: true
source: https://github.com/alchemyplatform/alchemy-mcp-server
tags: [mcp, finance-payments]
---

# alchemy/alchemy-mcp-server

> [!info] Small context
> Interact with Alchemy's blockchain APIs.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [alchemy/alchemy-mcp-server](https://github.com/alchemyplatform/alchemy-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Interact with Alchemy's blockchain APIs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alchemy - alchemy-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
