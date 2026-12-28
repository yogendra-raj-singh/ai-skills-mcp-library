---
type: mcp
category: Shopping & E-commerce
name: apiguru-app/agent-kit
repo: apiguru-app/agent-kit
official: true
source: https://github.com/apiguru-app/agent-kit
tags: [mcp, shopping-e-commerce]
---

# apiguru-app/agent-kit

> [!info] Small context
> Live Amazon marketplace data across 20 countries: product details, reviews, keyword search, best-sellers, deals, offers/buy box/stock and seller profiles. Hosted keyless endpoint (free calls, then x402 pay-per-call in USDC) or an API key; also runs locally via `uvx apiguru-mcp`.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [apiguru-app/agent-kit](https://github.com/apiguru-app/agent-kit)
- **Official / reference server:** ✅ yes
- **Listed under:** E-Commerce

## What it does
Live Amazon marketplace data across 20 countries: product details, reviews, keyword search, best-sellers, deals, offers/buy box/stock and seller profiles. Hosted keyless endpoint (free calls, then x402 pay-per-call in USDC) or an API key; also runs locally via `uvx apiguru-mcp`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "apiguru-app - agent-kit": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
