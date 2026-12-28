---
type: mcp
category: Databases & Storage
name: pgtuner_mcp
repo: isdaniel/pgtuner_mcp
official: false
source: https://github.com/isdaniel/pgtuner_mcp
tags: [mcp, databases-storage]
---

# pgtuner_mcp

> [!info] Small context
> PostgreSQL performance tuning.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [pgtuner_mcp](https://github.com/isdaniel/pgtuner_mcp)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
PostgreSQL performance tuning.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pgtuner_mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
