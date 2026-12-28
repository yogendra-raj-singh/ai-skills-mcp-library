---
type: mcp
category: Databases & Storage
name: kiliczsh/mcp-mongo-server
repo: kiliczsh/mcp-mongo-server
official: false
source: https://github.com/kiliczsh/mcp-mongo-server
tags: [mcp, databases-storage]
---

# kiliczsh/mcp-mongo-server

> [!info] Small context
> MongoDB database integration.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [kiliczsh/mcp-mongo-server](https://github.com/kiliczsh/mcp-mongo-server)
- **Official / reference server:** —
- **Listed under:** Databases

## What it does
MongoDB database integration.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kiliczsh - mcp-mongo-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
