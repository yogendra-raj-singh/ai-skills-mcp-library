---
type: mcp
category: Notes & Knowledge
name: contextstream/mcp-server
repo: contextstream/mcp-server
official: false
source: https://github.com/contextstream/mcp-server
tags: [mcp, notes-knowledge]
---

# contextstream/mcp-server

> [!info] Small context
> Persistent memory for AI coding tools with semantic code search, knowledge graphs, impact analysis and decision tracking.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [contextstream/mcp-server](https://github.com/contextstream/mcp-server)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Persistent memory for AI coding tools with semantic code search, knowledge graphs, impact analysis and decision tracking.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "contextstream - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
