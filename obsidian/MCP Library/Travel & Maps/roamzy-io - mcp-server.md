---
type: mcp
category: Travel & Maps
name: roamzy-io/mcp-server
repo: roamzy-io/mcp-server
official: true
source: https://github.com/roamzy-io/mcp-server
tags: [mcp, travel-maps]
---

# roamzy-io/mcp-server

> [!info] Small context
> Buy and manage a global eSIM, paying per MB in USDT or USDC on chains such as TRON, Solana, Polygon and TON.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [roamzy-io/mcp-server](https://github.com/roamzy-io/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Buy and manage a global eSIM, paying per MB in USDT or USDC on chains such as TRON, Solana, Polygon and TON.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "roamzy-io - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
