---
type: mcp
category: Weather & Environment
name: klabianco/plantrip-mcp-server
repo: klabianco/plantrip-mcp-server
official: false
source: https://github.com/klabianco/plantrip-mcp-server
tags: [mcp, weather-environment]
---

# klabianco/plantrip-mcp-server

> [!info] Small context
> Travel planning via Plantrip: day-by-day itineraries, packing lists, weather insights and trip cost estimates, each as a shareable page.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [klabianco/plantrip-mcp-server](https://github.com/klabianco/plantrip-mcp-server)
- **Official / reference server:** —
- **Listed under:** Travel & Transportation

## What it does
Travel planning via Plantrip: day-by-day itineraries, packing lists, weather insights and trip cost estimates, each as a shareable page.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "klabianco - plantrip-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
