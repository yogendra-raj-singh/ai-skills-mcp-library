---
type: mcp
category: Finance & Payments
name: ENTIA-IA/entia-mcp-server
repo: ENTIA-IA/entia-mcp-server
official: true
source: https://github.com/ENTIA-IA/entia-mcp-server
tags: [mcp, finance-payments]
---

# ENTIA-IA/entia-mcp-server

> [!info] Small context
> Business identity data: company verification, VAT, BORME, GLEIF, ownership and risk signals across many countries.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [ENTIA-IA/entia-mcp-server](https://github.com/ENTIA-IA/entia-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Business identity data: company verification, VAT, BORME, GLEIF, ownership and risk signals across many countries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "entia-ia - entia-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
