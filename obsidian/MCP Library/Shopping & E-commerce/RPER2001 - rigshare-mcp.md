---
type: mcp
category: Shopping & E-commerce
name: RPER2001/rigshare-mcp
repo: RPER2001/rigshare-mcp
official: false
source: https://github.com/RPER2001/rigshare-mcp
tags: [mcp, shopping-e-commerce]
---

# RPER2001/rigshare-mcp

> [!info] Small context
> Rent GPUs, robots, drones and construction equipment on RIGShare: quote, book, run remote sessions, publish listings and onboard equipment owners.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [RPER2001/rigshare-mcp](https://github.com/RPER2001/rigshare-mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
Rent GPUs, robots, drones and construction equipment on RIGShare: quote, book, run remote sessions, publish listings and onboard equipment owners.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rper2001 - rigshare-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
