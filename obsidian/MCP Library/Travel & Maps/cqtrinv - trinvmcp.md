---
type: mcp
category: Travel & Maps
name: cqtrinv/trinvmcp
repo: cqtrinv/trinvmcp
official: false
source: https://github.com/cqtrinv/trinvmcp
tags: [mcp, travel-maps]
---

# cqtrinv/trinvmcp

> [!info] Small context
> Explore French communes and cadastral parcels by name and surface area.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [cqtrinv/trinvmcp](https://github.com/cqtrinv/trinvmcp)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Explore French communes and cadastral parcels by name and surface area.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cqtrinv - trinvmcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
