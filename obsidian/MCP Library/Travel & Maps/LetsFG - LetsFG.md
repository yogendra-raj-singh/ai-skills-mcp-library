---
type: mcp
category: Travel & Maps
name: LetsFG/LetsFG
repo: LetsFG/LetsFG
official: true
source: https://github.com/LetsFG/LetsFG
tags: [mcp, travel-maps]
---

# LetsFG/LetsFG

> [!info] Small context
> Search and book flights from hundreds of airlines, plus hotels; nothing is booked until you approve by email. Checks every nearby airport, bag prices and each flight's on-time record.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [LetsFG/LetsFG](https://github.com/LetsFG/LetsFG)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Search and book flights from hundreds of airlines, plus hotels; nothing is booked until you approve by email. Checks every nearby airport, bag prices and each flight's on-time record.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "letsfg - letsfg": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
