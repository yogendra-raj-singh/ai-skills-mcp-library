---
type: mcp
category: Travel & Maps
name: HemmaBo-se/hemmabo-mcp-server
repo: HemmaBo-se/hemmabo-mcp-server
official: true
source: https://github.com/HemmaBo-se/hemmabo-mcp-server
tags: [mcp, travel-maps]
---

# HemmaBo-se/hemmabo-mcp-server

> [!info] Small context
> Direct booking for vacation rentals: discover a host's domain, verify signed stay offers, check live availability and prices, and book with the host.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [HemmaBo-se/hemmabo-mcp-server](https://github.com/HemmaBo-se/hemmabo-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Direct booking for vacation rentals: discover a host's domain, verify signed stay offers, check live availability and prices, and book with the host.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hemmabo-se - hemmabo-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
