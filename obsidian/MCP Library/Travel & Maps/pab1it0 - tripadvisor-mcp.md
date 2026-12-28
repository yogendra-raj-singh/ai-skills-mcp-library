---
type: mcp
category: Travel & Maps
name: pab1it0/tripadvisor-mcp
repo: pab1it0/tripadvisor-mcp
official: false
source: https://github.com/pab1it0/tripadvisor-mcp
tags: [mcp, travel-maps]
---

# pab1it0/tripadvisor-mcp

> [!info] Small context
> Tripadvisor API access: location data, reviews and photos.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [pab1it0/tripadvisor-mcp](https://github.com/pab1it0/tripadvisor-mcp)
- **Official / reference server:** —
- **Listed under:** Travel & Transportation

## What it does
Tripadvisor API access: location data, reviews and photos.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pab1it0 - tripadvisor-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
