---
type: mcp
category: Shopping & E-commerce
name: agentcentral-to/agent-central-mcp
repo: agentcentral-to/agent-central-mcp
official: false
source: https://github.com/agentcentral-to/agent-central-mcp
tags: [mcp, shopping-e-commerce]
---

# agentcentral-to/agent-central-mcp

> [!info] Small context
> Amazon Seller Central and Amazon Ads data: inventory, orders, catalog, finance, fulfillment and advertising.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [agentcentral-to/agent-central-mcp](https://github.com/agentcentral-to/agent-central-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Amazon Seller Central and Amazon Ads data: inventory, orders, catalog, finance, fulfillment and advertising.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agentcentral-to - agent-central-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
