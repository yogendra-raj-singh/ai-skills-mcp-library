---
type: mcp
category: Health & Fitness
name: touchlinewire/touchlinewire-mcp
repo: touchlinewire/touchlinewire-mcp
official: true
source: https://github.com/touchlinewire/touchlinewire-mcp
tags: [mcp, health-fitness]
---

# touchlinewire/touchlinewire-mcp

> [!info] Small context
> Zero-auth Fantasy Premier League (FPL) expected minutes, captaincy picks, differentials & transfer trends, plus Premier League predicted starting XIs, injuries, referees, match reports and standings.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [touchlinewire/touchlinewire-mcp](https://github.com/touchlinewire/touchlinewire-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Sports

## What it does
Zero-auth Fantasy Premier League (FPL) expected minutes, captaincy picks, differentials & transfer trends, plus Premier League predicted starting XIs, injuries, referees, match reports and standings.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "touchlinewire - touchlinewire-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
