---
type: mcp
category: Health & Fitness
name: iFan6oy/flash-props-mcp
repo: iFan6oy/flash-props-mcp
official: false
source: https://github.com/iFan6oy/flash-props-mcp
tags: [mcp, health-fitness]
---

# iFan6oy/flash-props-mcp

> [!info] Small context
> Live sports betting player props for NBA, MLB, NFL, NHL, NCAA and soccer, unified from sportsbooks with American odds, pre-game and live.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [iFan6oy/flash-props-mcp](https://github.com/iFan6oy/flash-props-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Live sports betting player props for NBA, MLB, NFL, NHL, NCAA and soccer, unified from sportsbooks with American odds, pre-game and live.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ifan6oy - flash-props-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
