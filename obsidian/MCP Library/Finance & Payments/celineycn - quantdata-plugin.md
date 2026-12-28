---
type: mcp
category: Finance & Payments
name: celineycn/quantdata-plugin
repo: celineycn/quantdata-plugin
official: true
source: https://github.com/celineycn/quantdata-plugin
tags: [mcp, finance-payments]
---

# celineycn/quantdata-plugin

> [!info] Small context
> Market statistics for US stocks and ETFs, futures, HK and A-shares: day-type probabilities, Weis volume waves, options max pain and dealer gamma (GEX).

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [celineycn/quantdata-plugin](https://github.com/celineycn/quantdata-plugin)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Market statistics for US stocks and ETFs, futures, HK and A-shares: day-type probabilities, Weis volume waves, options max pain and dealer gamma (GEX).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "celineycn - quantdata-plugin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
