---
type: mcp
category: Shopping & E-commerce
name: mambalabsdev/mcp-ecommerce-platform-profiler
repo: mambalabsdev/mcp-ecommerce-platform-profiler
official: false
source: https://github.com/mambalabsdev/mcp-ecommerce-platform-profiler
tags: [mcp, shopping-e-commerce]
---

# mambalabsdev/mcp-ecommerce-platform-profiler

> [!info] Small context
> Detects the ecommerce platform, payment providers, and catalog size behind a storefront.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [mambalabsdev/mcp-ecommerce-platform-profiler](https://github.com/mambalabsdev/mcp-ecommerce-platform-profiler)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Detects the ecommerce platform, payment providers, and catalog size behind a storefront.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-ecommerce-platform-profiler": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
