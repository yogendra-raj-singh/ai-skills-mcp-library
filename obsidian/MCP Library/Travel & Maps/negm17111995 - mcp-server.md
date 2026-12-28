---
type: mcp
category: Travel & Maps
name: negm17111995/mcp-server
repo: negm17111995/mcp-server
official: true
source: https://github.com/negm17111995/mcp-server
tags: [mcp, travel-maps]
---

# negm17111995/mcp-server

> [!info] Small context
> MAQAMI hotel and flight search with live rates and hotel details, then a secure checkout link on book.maqami.co.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [negm17111995/mcp-server](https://github.com/negm17111995/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
MAQAMI hotel and flight search with live rates and hotel details, then a secure checkout link on book.maqami.co.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "negm17111995 - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
