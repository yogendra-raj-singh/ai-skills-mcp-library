---
type: mcp
category: Health & Fitness
name: io.github.PhilipAD/health-export-mcp
repo: PhilipAD/health-export-mcp
official: false
source: https://github.com/PhilipAD/health-export-mcp
tags: [mcp, health-fitness]
---

# io.github.PhilipAD/health-export-mcp

> [!info] Small context
> Read-only, local-first queries of Apple Health metrics.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [io.github.PhilipAD/health-export-mcp](https://github.com/PhilipAD/health-export-mcp)
- **Official / reference server:** —
- **Listed under:** Health & Wellness

## What it does
Read-only, local-first queries of Apple Health metrics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "io.github.philipad - health-export-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
