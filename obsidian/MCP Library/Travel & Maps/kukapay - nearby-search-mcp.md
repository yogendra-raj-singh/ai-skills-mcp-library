---
type: mcp
category: Travel & Maps
name: kukapay/nearby-search-mcp
repo: kukapay/nearby-search-mcp
official: false
source: https://github.com/kukapay/nearby-search-mcp
tags: [mcp, travel-maps]
---

# kukapay/nearby-search-mcp

> [!info] Small context
> Nearby place search with IP-based location detection.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [kukapay/nearby-search-mcp](https://github.com/kukapay/nearby-search-mcp)
- **Official / reference server:** —
- **Listed under:** Location Services

## What it does
Nearby place search with IP-based location detection.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kukapay - nearby-search-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
