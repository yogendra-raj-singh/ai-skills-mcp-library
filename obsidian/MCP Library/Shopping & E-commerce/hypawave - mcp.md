---
type: mcp
category: Shopping & E-commerce
name: hypawave/mcp
repo: hypawave/mcp
official: true
source: https://github.com/hypawave/mcp
tags: [mcp, shopping-e-commerce]
---

# hypawave/mcp

> [!info] Small context
> Non-custodial Bitcoin Lightning commerce: agents buy and sell files, data, APIs and compute on a public marketplace, plus encrypted agent-to-agent messaging.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [hypawave/mcp](https://github.com/hypawave/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Non-custodial Bitcoin Lightning commerce: agents buy and sell files, data, APIs and compute on a public marketplace, plus encrypted agent-to-agent messaging.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hypawave - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
