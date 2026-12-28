---
type: mcp
category: Developer Tools & Git
name: api7/apisix-mcp
repo: api7/apisix-mcp
official: true
source: https://github.com/api7/apisix-mcp
tags: [mcp, developer-tools-git]
---

# api7/apisix-mcp

> [!info] Small context
> Query and manage all resources in Apache APISIX.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [api7/apisix-mcp](https://github.com/api7/apisix-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Query and manage all resources in Apache APISIX.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "api7 - apisix-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
