---
type: mcp
category: Developer Tools & Git
name: gofireflyio/firefly-mcp
repo: gofireflyio/firefly-mcp
official: true
source: https://github.com/gofireflyio/firefly-mcp
tags: [mcp, developer-tools-git]
---

# gofireflyio/firefly-mcp

> [!info] Small context
> Discover, manage and codify cloud resources with Firefly.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [gofireflyio/firefly-mcp](https://github.com/gofireflyio/firefly-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Discover, manage and codify cloud resources with Firefly.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gofireflyio - firefly-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
