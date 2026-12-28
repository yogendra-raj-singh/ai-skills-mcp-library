---
type: mcp
category: Shopping & E-commerce
name: slookisen/lokal
repo: slookisen/lokal
official: false
source: https://github.com/slookisen/lokal
tags: [mcp, shopping-e-commerce]
---

# slookisen/lokal

> [!info] Small context
> Find local food producers in Norway (farms, REKO rings, farmers' markets, farm shops) with Norwegian/English search, geo-filtering and A2A support.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [slookisen/lokal](https://github.com/slookisen/lokal)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Find local food producers in Norway (farms, REKO rings, farmers' markets, farm shops) with Norwegian/English search, geo-filtering and A2A support.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "slookisen - lokal": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
