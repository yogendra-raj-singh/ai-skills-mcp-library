---
type: mcp
category: Media & Entertainment
name: tomholford/mcp-tic-tac-toe
repo: tomholford/mcp-tic-tac-toe
official: false
source: https://github.com/tomholford/mcp-tic-tac-toe
tags: [mcp, media-entertainment]
---

# tomholford/mcp-tic-tac-toe

> [!info] Small context
> Play Tic Tac Toe against an AI opponent.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [tomholford/mcp-tic-tac-toe](https://github.com/tomholford/mcp-tic-tac-toe)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Play Tic Tac Toe against an AI opponent.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tomholford - mcp-tic-tac-toe": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
