---
type: mcp
category: Travel & Maps
name: onvaou-app/onvaou-itineraires-mcp
repo: onvaou-app/onvaou-itineraires-mcp
official: true
source: https://github.com/onvaou-app/onvaou-itineraires-mcp
tags: [mcp, travel-maps]
---

# onvaou-app/onvaou-itineraires-mcp

> [!info] Small context
> Bike, e-bike, kick scooter, motorcycle, wheelchair and walking routes across Europe from the On va où ? Routing API, with safe, balanced and fast variants.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [onvaou-app/onvaou-itineraires-mcp](https://github.com/onvaou-app/onvaou-itineraires-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Bike, e-bike, kick scooter, motorcycle, wheelchair and walking routes across Europe from the On va où ? Routing API, with safe, balanced and fast variants.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "onvaou-app - onvaou-itineraires-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
