---
type: mcp
category: Media & Entertainment
name: kkjdaniel/bgg-mcp
repo: kkjdaniel/bgg-mcp
official: false
source: https://github.com/kkjdaniel/bgg-mcp
tags: [mcp, media-entertainment]
---

# kkjdaniel/bgg-mcp

> [!info] Small context
> Board game data via the BoardGameGeek XML API2.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [kkjdaniel/bgg-mcp](https://github.com/kkjdaniel/bgg-mcp)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Board game data via the BoardGameGeek XML API2.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kkjdaniel - bgg-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
