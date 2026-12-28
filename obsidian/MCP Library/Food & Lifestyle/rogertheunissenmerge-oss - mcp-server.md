---
type: mcp
category: Food & Lifestyle
name: rogertheunissenmerge-oss/mcp-server
repo: rogertheunissenmerge-oss/mcp-server
official: false
source: https://github.com/rogertheunissenmerge-oss/mcp-server
tags: [mcp, food-lifestyle]
---

# rogertheunissenmerge-oss/mcp-server

> [!info] Small context
> Wine pairing recommendations for meals, ingredients or recipe URLs. Supports API key or x402 (USDC on Base) payments.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [rogertheunissenmerge-oss/mcp-server](https://github.com/rogertheunissenmerge-oss/mcp-server)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Wine pairing recommendations for meals, ingredients or recipe URLs. Supports API key or x402 (USDC on Base) payments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rogertheunissenmerge-oss - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
