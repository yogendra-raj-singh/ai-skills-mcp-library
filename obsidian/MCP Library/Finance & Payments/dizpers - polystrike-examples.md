---
type: mcp
category: Finance & Payments
name: dizpers/polystrike-examples
repo: dizpers/polystrike-examples
official: true
source: https://github.com/dizpers/polystrike-examples
tags: [mcp, finance-payments]
---

# dizpers/polystrike-examples

> [!info] Small context
> Live Elon Musk and Ted Cruz tweet feeds and counters for Polymarket tweet-count markets, comparing real, XTracker oracle and UI counts.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [dizpers/polystrike-examples](https://github.com/dizpers/polystrike-examples)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Live Elon Musk and Ted Cruz tweet feeds and counters for Polymarket tweet-count markets, comparing real, XTracker oracle and UI counts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dizpers - polystrike-examples": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
