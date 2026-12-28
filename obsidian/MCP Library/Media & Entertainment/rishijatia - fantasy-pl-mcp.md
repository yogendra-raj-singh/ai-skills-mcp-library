---
type: mcp
category: Media & Entertainment
name: rishijatia/fantasy-pl-mcp
repo: rishijatia/fantasy-pl-mcp
official: false
source: https://github.com/rishijatia/fantasy-pl-mcp/
tags: [mcp, media-entertainment]
---

# rishijatia/fantasy-pl-mcp

> [!info] Small context
> Real-time Fantasy Premier League data and analysis.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [rishijatia/fantasy-pl-mcp](https://github.com/rishijatia/fantasy-pl-mcp/)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Real-time Fantasy Premier League data and analysis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rishijatia - fantasy-pl-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
