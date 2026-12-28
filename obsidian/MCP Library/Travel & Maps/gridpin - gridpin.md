---
type: mcp
category: Travel & Maps
name: gridpin/gridpin
repo: gridpin/gridpin
official: true
source: https://github.com/gridpin/gridpin/tree/main/mcp
tags: [mcp, travel-maps]
---

# gridpin/gridpin

> [!info] Small context
> Offline geocoding and reverse geocoding from one local file per country (BR, DE, ES, FR, IT, NL, RS); no API key, queries stay on the machine.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [gridpin/gridpin](https://github.com/gridpin/gridpin/tree/main/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Offline geocoding and reverse geocoding from one local file per country (BR, DE, ES, FR, IT, NL, RS); no API key, queries stay on the machine.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gridpin - gridpin": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
