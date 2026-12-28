---
type: mcp
category: Finance & Payments
name: xsf0221/pattern-vista-cli
repo: xsf0221/pattern-vista-cli
official: true
source: https://github.com/xsf0221/pattern-vista-cli
tags: [mcp, finance-payments]
---

# xsf0221/pattern-vista-cli

> [!info] Small context
> End-of-day S&P 500 and Nasdaq 100 technicals: distance from the 200-day average, breadth above it, and nightly chart patterns with historical win rates.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [xsf0221/pattern-vista-cli](https://github.com/xsf0221/pattern-vista-cli)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
End-of-day S&P 500 and Nasdaq 100 technicals: distance from the 200-day average, breadth above it, and nightly chart patterns with historical win rates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "xsf0221 - pattern-vista-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
