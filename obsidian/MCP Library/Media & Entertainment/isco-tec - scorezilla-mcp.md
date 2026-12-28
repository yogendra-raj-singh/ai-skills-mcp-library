---
type: mcp
category: Media & Entertainment
name: isco-tec/scorezilla-mcp
repo: isco-tec/scorezilla-mcp
official: true
source: https://github.com/isco-tec/scorezilla-mcp
tags: [mcp, media-entertainment]
---

# isco-tec/scorezilla-mcp

> [!info] Small context
> Provision and inspect Scorezilla leaderboards, including one-step setup of a game, board and keys with ready-to-use SDK code.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [isco-tec/scorezilla-mcp](https://github.com/isco-tec/scorezilla-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Gaming

## What it does
Provision and inspect Scorezilla leaderboards, including one-step setup of a game, board and keys with ready-to-use SDK code.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "isco-tec - scorezilla-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
