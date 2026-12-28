---
type: mcp
category: Health & Fitness
name: r-huijts/strava-mcp
repo: r-huijts/strava-mcp
official: false
source: https://github.com/r-huijts/strava-mcp
tags: [mcp, health-fitness]
---

# r-huijts/strava-mcp

> [!info] Small context
> Access Strava data via the Strava API.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [r-huijts/strava-mcp](https://github.com/r-huijts/strava-mcp)
- **Official / reference server:** —
- **Listed under:** Sports

## What it does
Access Strava data via the Strava API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "r-huijts - strava-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
