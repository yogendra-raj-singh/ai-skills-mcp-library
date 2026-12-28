---
type: mcp
category: Notes & Knowledge
name: entanglr/zettelkasten-mcp
repo: entanglr/zettelkasten-mcp
official: false
source: https://github.com/entanglr/zettelkasten-mcp
tags: [mcp, notes-knowledge]
---

# entanglr/zettelkasten-mcp

> [!info] Small context
> Zettelkasten knowledge management: create, link and search atomic notes.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [entanglr/zettelkasten-mcp](https://github.com/entanglr/zettelkasten-mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Zettelkasten knowledge management: create, link and search atomic notes.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "entanglr - zettelkasten-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
