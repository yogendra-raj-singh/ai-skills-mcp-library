---
type: mcp
category: Travel & Maps
name: eSimfly-Official/esimfly-mcp
repo: eSimfly-Official/esimfly-mcp
official: true
source: https://github.com/eSimfly-Official/esimfly-mcp
tags: [mcp, travel-maps]
---

# eSimfly-Official/esimfly-mcp

> [!info] Small context
> Official eSIMfly Business API for eSIM resellers: search wholesale data plans for 200+ countries, check balance and usage, diagnose connectivity from live network data, and order or top up eSIMs. Hosted at https://mcp.esimfly.net/mcp (OAuth), or `npx -y @esimfly/mcp`.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [eSimfly-Official/esimfly-mcp](https://github.com/eSimfly-Official/esimfly-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Official eSIMfly Business API for eSIM resellers: search wholesale data plans for 200+ countries, check balance and usage, diagnose connectivity from live network data, and order or top up eSIMs. Hosted at https://mcp.esimfly.net/mcp (OAuth), or `npx -y @esimfly/mcp`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "esimfly-official - esimfly-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
