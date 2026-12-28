---
type: mcp
category: Health & Fitness
name: oddsrelay/oddsrelay-mcp
repo: oddsrelay/oddsrelay-mcp
official: true
source: https://github.com/oddsrelay/oddsrelay-mcp
tags: [mcp, health-fitness]
---

# oddsrelay/oddsrelay-mcp

> [!info] Small context
> Official OddsRelay server: UK and Irish bookmaker and exchange odds, matched boards, one event's prices, and the sport, bookmaker and coverage lists. Read-only; every call that spends tokens is priced first and capped.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [oddsrelay/oddsrelay-mcp](https://github.com/oddsrelay/oddsrelay-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Sports

## What it does
Official OddsRelay server: UK and Irish bookmaker and exchange odds, matched boards, one event's prices, and the sport, bookmaker and coverage lists. Read-only; every call that spends tokens is priced first and capped.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "oddsrelay - oddsrelay-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
