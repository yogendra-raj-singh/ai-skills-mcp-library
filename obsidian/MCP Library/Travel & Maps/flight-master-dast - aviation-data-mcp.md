---
type: mcp
category: Travel & Maps
name: flight-master-dast/aviation-data-mcp
repo: flight-master-dast/aviation-data-mcp
official: true
source: https://github.com/flight-master-dast/aviation-data-mcp
tags: [mcp, travel-maps]
---

# flight-master-dast/aviation-data-mcp

> [!info] Small context
> Flight Master DAST aviation data: flight status, route search, onboard comfort, delay and cancellation risk, airport weather and flight trajectories.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [flight-master-dast/aviation-data-mcp](https://github.com/flight-master-dast/aviation-data-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Flight Master DAST aviation data: flight status, route search, onboard comfort, delay and cancellation risk, airport weather and flight trajectories.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "flight-master-dast - aviation-data-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
