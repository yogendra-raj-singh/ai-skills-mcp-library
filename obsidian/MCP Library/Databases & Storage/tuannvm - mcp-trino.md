---
type: mcp
category: Databases & Storage
name: tuannvm/mcp-trino
repo: tuannvm/mcp-trino
official: false
source: https://github.com/tuannvm/mcp-trino
tags: [mcp, databases-storage]
---

# tuannvm/mcp-trino

> [!info] Small context
> Trino integration.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [tuannvm/mcp-trino](https://github.com/tuannvm/mcp-trino)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Trino integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tuannvm - mcp-trino": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
