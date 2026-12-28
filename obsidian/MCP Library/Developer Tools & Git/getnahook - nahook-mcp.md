---
type: mcp
category: Developer Tools & Git
name: getnahook/nahook-mcp
repo: getnahook/nahook-mcp
official: true
source: https://github.com/getnahook/nahook-mcp
tags: [mcp, developer-tools-git]
---

# getnahook/nahook-mcp

> [!info] Small context
> Nahook webhook platform: trigger webhooks, inspect deliveries, retry failures and manage endpoints.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [getnahook/nahook-mcp](https://github.com/getnahook/nahook-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Nahook webhook platform: trigger webhooks, inspect deliveries, retry failures and manage endpoints.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getnahook - nahook-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
