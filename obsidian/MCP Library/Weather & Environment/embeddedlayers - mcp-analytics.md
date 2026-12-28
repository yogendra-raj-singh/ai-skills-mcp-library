---
type: mcp
category: Weather & Environment
name: embeddedlayers/mcp-analytics
repo: embeddedlayers/mcp-analytics
official: false
source: https://github.com/embeddedlayers/mcp-analytics
tags: [mcp, weather-environment]
---

# embeddedlayers/mcp-analytics

> [!info] Small context
> Statistical analysis, forecasting and ML on CSV files or live data from Shopify, Stripe, GA4 and more, with interactive HTML reports.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [embeddedlayers/mcp-analytics](https://github.com/embeddedlayers/mcp-analytics)
- **Official / reference server:** —
- **Listed under:** Customer Data Platforms

## What it does
Statistical analysis, forecasting and ML on CSV files or live data from Shopify, Stripe, GA4 and more, with interactive HTML reports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "embeddedlayers - mcp-analytics": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
