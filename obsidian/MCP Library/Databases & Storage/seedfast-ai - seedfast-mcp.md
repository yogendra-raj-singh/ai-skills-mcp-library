---
type: mcp
category: Databases & Storage
name: seedfast-ai/seedfast-mcp
repo: seedfast-ai/seedfast-mcp
official: true
source: https://github.com/seedfast-ai/seedfast-mcp
tags: [mcp, databases-storage]
---

# seedfast-ai/seedfast-mcp

> [!info] Small context
> Fill a PostgreSQL database with synthetic test data generated from its live schema: plan, run and track seeds without production data.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [seedfast-ai/seedfast-mcp](https://github.com/seedfast-ai/seedfast-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Databases

## What it does
Fill a PostgreSQL database with synthetic test data generated from its live schema: plan, run and track seeds without production data.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "seedfast-ai - seedfast-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
