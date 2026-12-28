---
type: mcp
category: Travel & Maps
name: SimvitoTeam/simvito-mcp
repo: SimvitoTeam/simvito-mcp
official: true
source: https://github.com/SimvitoTeam/simvito-mcp
tags: [mcp, travel-maps]
---

# SimvitoTeam/simvito-mcp

> [!info] Small context
> Compare travel eSIM plans by price, data and validity, see the local networks (4G/5G) each plan uses, check whether a phone supports eSIM and get a checkout link on simvito.com.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [SimvitoTeam/simvito-mcp](https://github.com/SimvitoTeam/simvito-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Compare travel eSIM plans by price, data and validity, see the local networks (4G/5G) each plan uses, check whether a phone supports eSIM and get a checkout link on simvito.com.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "simvitoteam - simvito-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
