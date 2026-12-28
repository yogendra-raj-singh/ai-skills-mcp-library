---
type: mcp
category: Shopping & E-commerce
name: TheCartAI/cartai-mcp-server
repo: TheCartAI/cartai-mcp-server
official: true
source: https://github.com/TheCartAI/cartai-mcp-server
tags: [mcp, shopping-e-commerce]
---

# TheCartAI/cartai-mcp-server

> [!info] Small context
> Agentic checkout for platforms. Search products, get live pricing with tax and shipping, and place orders on guest and login gated merchant sites worldwide. Pauses to ask the customer for verification codes or missing details, and pays through an agent wallet (Visa Intelligent Commerce, Mastercard Agent Pay, Stripe Link).

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [TheCartAI/cartai-mcp-server](https://github.com/TheCartAI/cartai-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Agentic checkout for platforms. Search products, get live pricing with tax and shipping, and place orders on guest and login gated merchant sites worldwide. Pauses to ask the customer for verification codes or missing details, and pays through an agent wallet (Visa Intelligent Commerce, Mastercard Agent Pay, Stripe Link).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thecartai - cartai-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
