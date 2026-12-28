---
type: mcp
category: Databases & Storage
name: sam1siam/astrofabric-mcp
repo: sam1siam/astrofabric-mcp
official: true
source: https://github.com/sam1siam/astrofabric-mcp
tags: [mcp, databases-storage]
---

# sam1siam/astrofabric-mcp

> [!info] Small context
> Business intelligence: company and contact discovery, verification, enrichment, business signals, lists and governed delivery.

- **Category:** [[00 - Databases & Storage Index]]
- **Source:** [sam1siam/astrofabric-mcp](https://github.com/sam1siam/astrofabric-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
Business intelligence: company and contact discovery, verification, enrichment, business signals, lists and governed delivery.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sam1siam - astrofabric-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
