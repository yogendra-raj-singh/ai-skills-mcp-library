---
type: mcp
category: Notes & Knowledge
name: cameronrye/openzim-mcp
repo: cameronrye/openzim-mcp
official: false
source: https://github.com/cameronrye/openzim-mcp
tags: [mcp, notes-knowledge]
---

# cameronrye/openzim-mcp

> [!info] Small context
> Search and navigate Wikipedia and other ZIM-format knowledge archives offline, with smart retrieval and caching.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [cameronrye/openzim-mcp](https://github.com/cameronrye/openzim-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Search and navigate Wikipedia and other ZIM-format knowledge archives offline, with smart retrieval and caching.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cameronrye - openzim-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
