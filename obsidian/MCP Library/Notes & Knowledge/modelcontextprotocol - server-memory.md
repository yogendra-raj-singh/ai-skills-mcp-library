---
type: mcp
category: Notes & Knowledge
name: modelcontextprotocol/server-memory
repo: modelcontextprotocol/servers
official: false
source: https://github.com/modelcontextprotocol/servers/tree/main/src/memory
tags: [mcp, notes-knowledge]
---

# modelcontextprotocol/server-memory

> [!info] Small context
> Knowledge graph-based persistent memory for maintaining context.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [modelcontextprotocol/server-memory](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Knowledge graph-based persistent memory for maintaining context.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "modelcontextprotocol - server-memory": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
