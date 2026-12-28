---
type: mcp
category: Weather & Environment
name: whiteknightonhorse/APIbase
repo: whiteknightonhorse/APIbase
official: false
source: https://github.com/whiteknightonhorse/APIbase
tags: [mcp, weather-environment]
---

# whiteknightonhorse/APIbase

> [!info] Small context
> API hub covering travel (Amadeus, Sabre), Polymarket prediction markets, crypto and weather, paid per call via x402 in USDC.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [whiteknightonhorse/APIbase](https://github.com/whiteknightonhorse/APIbase)
- **Official / reference server:** —
- **Listed under:** Aggregators

## What it does
API hub covering travel (Amadeus, Sabre), Polymarket prediction markets, crypto and weather, paid per call via x402 in USDC.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "whiteknightonhorse - apibase": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
