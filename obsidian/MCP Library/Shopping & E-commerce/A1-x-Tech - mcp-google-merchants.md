---
type: mcp
category: Shopping & E-commerce
name: A1-x-Tech/mcp-google-merchants
repo: A1-x-Tech/mcp-google-merchants
official: false
source: https://github.com/A1-x-Tech/mcp-google-merchants
tags: [mcp, shopping-e-commerce]
---

# A1-x-Tech/mcp-google-merchants

> [!info] Small context
> Google Merchant Center: diagnose disapproved products and manage product data, promotions and reports.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [A1-x-Tech/mcp-google-merchants](https://github.com/A1-x-Tech/mcp-google-merchants)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Google Merchant Center: diagnose disapproved products and manage product data, promotions and reports.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "a1-x-tech - mcp-google-merchants": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
