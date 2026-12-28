---
type: mcp
category: Food & Lifestyle
name: ni-c/mealie-mcp
repo: ni-c/mealie-mcp
official: false
source: https://github.com/ni-c/mealie-mcp
tags: [mcp, food-lifestyle]
---

# ni-c/mealie-mcp

> [!info] Small context
> Access a self-hosted Mealie recipe manager: recipes, website and photo imports, meal plans and shopping lists, with a read-only mode.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [ni-c/mealie-mcp](https://github.com/ni-c/mealie-mcp)
- **Official / reference server:** —
- **Listed under:** Other Tools and Integrations

## What it does
Access a self-hosted Mealie recipe manager: recipes, website and photo imports, meal plans and shopping lists, with a read-only mode.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ni-c - mealie-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
