---
type: mcp
category: Travel & Maps
name: sitebox/kids-stay-mcp
repo: sitebox/kids-stay-mcp
official: true
source: https://github.com/sitebox/kids-stay-mcp
tags: [mcp, travel-maps]
---

# sitebox/kids-stay-mcp

> [!info] Small context
> Kid-friendly hotels in Japan: search by verified conditions such as baby beds, diaper-friendly baths and kids' meals, with sources and verification dates.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [sitebox/kids-stay-mcp](https://github.com/sitebox/kids-stay-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Travel & Transportation

## What it does
Kid-friendly hotels in Japan: search by verified conditions such as baby beds, diaper-friendly baths and kids' meals, with sources and verification dates.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sitebox - kids-stay-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
