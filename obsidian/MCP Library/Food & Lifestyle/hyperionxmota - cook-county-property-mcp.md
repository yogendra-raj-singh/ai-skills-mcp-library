---
type: mcp
category: Food & Lifestyle
name: hyperionxmota/cook-county-property-mcp
repo: hyperionxmota/cook-county-property-mcp
official: false
source: https://github.com/hyperionxmota/cook-county-property-mcp
tags: [mcp, food-lifestyle]
---

# hyperionxmota/cook-county-property-mcp

> [!info] Small context
> Cook County and Chicago property records by address or PIN: parcels, sales, building permits, tax assessments and comparables, paid per call via x402.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [hyperionxmota/cook-county-property-mcp](https://github.com/hyperionxmota/cook-county-property-mcp)
- **Official / reference server:** —
- **Listed under:** Real Estate

## What it does
Cook County and Chicago property records by address or PIN: parcels, sales, building permits, tax assessments and comparables, paid per call via x402.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hyperionxmota - cook-county-property-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
