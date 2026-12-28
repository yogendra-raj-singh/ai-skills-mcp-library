---
type: mcp
category: Media & Entertainment
name: pab1ito/chess-mcp
repo: pab1it0/chess-mcp
official: false
source: https://github.com/pab1it0/chess-mcp
tags: [mcp, media-entertainment]
---

# pab1ito/chess-mcp

> [!info] Small context
> Access Chess.com player data, game records and other public information.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [pab1ito/chess-mcp](https://github.com/pab1it0/chess-mcp)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Access Chess.com player data, game records and other public information.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pab1ito - chess-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
