---
type: mcp
category: Productivity & Office
name: wisflux/docmost-local-mcp
repo: wisflux/docmost-local-mcp
official: false
source: https://github.com/wisflux/docmost-local-mcp
tags: [mcp, productivity-office]
---

# wisflux/docmost-local-mcp

> [!info] Small context
> Read and write spaces, pages, comments and members in self-hosted Docmost, including the Community Edition.

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [wisflux/docmost-local-mcp](https://github.com/wisflux/docmost-local-mcp)
- **Official / reference server:** —
- **Listed under:** Workplace & Productivity

## What it does
Read and write spaces, pages, comments and members in self-hosted Docmost, including the Community Edition.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wisflux - docmost-local-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
