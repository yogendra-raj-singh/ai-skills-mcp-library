---
type: mcp
category: Developer Tools & Git
name: x402node/x402-mcp
repo: x402node/x402-mcp
official: true
source: https://github.com/x402node/x402-mcp
tags: [mcp, developer-tools-git]
---

# x402node/x402-mcp

> [!info] Small context
> Exposes x402-paid APIs discovered from Coinbase Bazaar, handling USDC micropayments on Base.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [x402node/x402-mcp](https://github.com/x402node/x402-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Exposes x402-paid APIs discovered from Coinbase Bazaar, handling USDC micropayments on Base.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "x402node - x402-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
