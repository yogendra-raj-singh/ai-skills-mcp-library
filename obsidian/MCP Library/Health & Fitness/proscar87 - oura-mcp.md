---
type: mcp
category: Health & Fitness
name: proscar87/oura-mcp
repo: proscar87/oura-mcp
official: false
source: https://github.com/proscar87/oura-mcp
tags: [mcp, health-fitness]
---

# proscar87/oura-mcp

> [!info] Small context
> Raw access to all Oura Ring API v2 collections with full pagination and page counts, without server-side analysis.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [proscar87/oura-mcp](https://github.com/proscar87/oura-mcp)
- **Official / reference server:** —
- **Listed under:** Health & Wellness

## What it does
Raw access to all Oura Ring API v2 collections with full pagination and page counts, without server-side analysis.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "proscar87 - oura-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
