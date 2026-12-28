---
type: mcp
category: Health & Fitness
name: guillochon/mlb-api-mcp
repo: guillochon/mlb-api-mcp
official: false
source: https://github.com/guillochon/mlb-api-mcp
tags: [mcp, health-fitness]
---

# guillochon/mlb-api-mcp

> [!info] Small context
> Proxy to the public MLB API for player info, stats and game information.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [guillochon/mlb-api-mcp](https://github.com/guillochon/mlb-api-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Proxy to the public MLB API for player info, stats and game information.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "guillochon - mlb-api-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
