---
type: mcp
category: Travel & Maps
name: gondola-ai/gondola-mcp
repo: gondola-ai/gondola-mcp
official: true
source: https://github.com/gondola-ai/gondola-mcp
tags: [mcp, travel-maps]
---

# gondola-ai/gondola-mcp

> [!info] Small context
> Cash and award (points) rates side by side for hotels, flights and rental cars, with cents-per-point valuations, loyalty balances, rate alerts and booking.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [gondola-ai/gondola-mcp](https://github.com/gondola-ai/gondola-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Cash and award (points) rates side by side for hotels, flights and rental cars, with cents-per-point valuations, loyalty balances, rate alerts and booking.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gondola-ai - gondola-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
