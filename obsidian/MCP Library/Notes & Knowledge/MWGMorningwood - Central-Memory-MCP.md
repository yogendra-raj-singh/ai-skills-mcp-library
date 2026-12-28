---
type: mcp
category: Notes & Knowledge
name: MWGMorningwood/Central-Memory-MCP
repo: MWGMorningwood/Central-Memory-MCP
official: false
source: https://github.com/MWGMorningwood/Central-Memory-MCP
tags: [mcp, notes-knowledge]
---

# MWGMorningwood/Central-Memory-MCP

> [!info] Small context
> Workspace-grounded knowledge graph shared by multiple developers, hosted on Azure Functions with Table storage.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [MWGMorningwood/Central-Memory-MCP](https://github.com/MWGMorningwood/Central-Memory-MCP)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Workspace-grounded knowledge graph shared by multiple developers, hosted on Azure Functions with Table storage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mwgmorningwood - central-memory-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
