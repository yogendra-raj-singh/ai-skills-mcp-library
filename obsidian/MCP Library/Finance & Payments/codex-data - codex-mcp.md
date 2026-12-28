---
type: mcp
category: Finance & Payments
name: codex-data/codex-mcp
repo: Codex-Data/codex-mcp
official: true
source: https://github.com/Codex-Data/codex-mcp
tags: [mcp, finance-payments]
---

# codex-data/codex-mcp

> [!info] Small context
> Real-time enriched blockchain and market data across many networks via the Codex API.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [codex-data/codex-mcp](https://github.com/Codex-Data/codex-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Real-time enriched blockchain and market data across many networks via the Codex API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "codex-data - codex-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
