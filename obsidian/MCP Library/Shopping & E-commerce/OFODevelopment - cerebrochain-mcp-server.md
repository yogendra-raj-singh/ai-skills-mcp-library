---
type: mcp
category: Shopping & E-commerce
name: OFODevelopment/cerebrochain-mcp-server
repo: OFODevelopment/cerebrochain-mcp-server
official: false
source: https://github.com/OFODevelopment/cerebrochain-mcp-server
tags: [mcp, shopping-e-commerce]
---

# OFODevelopment/cerebrochain-mcp-server

> [!info] Small context
> Supply chain and logistics tools: carrier rate shopping, inventory management, order tracking, fleet logistics and demand forecasting.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [OFODevelopment/cerebrochain-mcp-server](https://github.com/OFODevelopment/cerebrochain-mcp-server)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Supply chain and logistics tools: carrier rate shopping, inventory management, order tracking, fleet logistics and demand forecasting.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ofodevelopment - cerebrochain-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
