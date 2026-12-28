---
type: mcp
category: Notes & Knowledge
name: louis030195/easy-obsidian-mcp
repo: louis030195/easy-obsidian-mcp
official: false
source: https://github.com/louis030195/easy-obsidian-mcp
tags: [mcp, notes-knowledge]
---

# louis030195/easy-obsidian-mcp

> [!info] Small context
> Create, read, update and search notes in local Obsidian vaults via filesystem access.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [louis030195/easy-obsidian-mcp](https://github.com/louis030195/easy-obsidian-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Create, read, update and search notes in local Obsidian vaults via filesystem access.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "louis030195 - easy-obsidian-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
