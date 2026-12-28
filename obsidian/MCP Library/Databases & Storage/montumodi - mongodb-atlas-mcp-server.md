---
type: mcp
category: Databases & Storage
name: montumodi/mongodb-atlas-mcp-server
repo: montumodi/mongodb-atlas-mcp-server
official: false
source: https://github.com/montumodi/mongodb-atlas-mcp-server
tags: [mcp, databases-storage]
---

# montumodi/mongodb-atlas-mcp-server

> [!info] Small context
> Access the MongoDB Atlas API.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [montumodi/mongodb-atlas-mcp-server](https://github.com/montumodi/mongodb-atlas-mcp-server)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
Access the MongoDB Atlas API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "montumodi - mongodb-atlas-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
