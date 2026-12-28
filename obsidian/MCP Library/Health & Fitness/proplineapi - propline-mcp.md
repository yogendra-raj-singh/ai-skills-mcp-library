---
type: mcp
category: Health & Fitness
name: proplineapi/propline-mcp
repo: proplineapi/propline-mcp
official: false
source: https://github.com/proplineapi/propline-mcp
tags: [mcp, health-fitness]
---

# proplineapi/propline-mcp

> [!info] Small context
> Live sports betting odds, cross-book +EV and graded prop resolution against box scores for MLB, NBA, NHL, NFL, soccer and UFC.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [proplineapi/propline-mcp](https://github.com/proplineapi/propline-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Live sports betting odds, cross-book +EV and graded prop resolution against box scores for MLB, NBA, NHL, NFL, soccer and UFC.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "proplineapi - propline-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
