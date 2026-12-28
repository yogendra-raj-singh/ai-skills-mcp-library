---
type: mcp
category: Travel & Maps
name: 930m310n/geomelon-mcp
repo: 930m310n/geomelon-mcp
official: true
source: https://github.com/930m310n/geomelon-mcp
tags: [mcp, travel-maps]
---

# 930m310n/geomelon-mcp

> [!info] Small context
> Cities, countries, regions and languages with multilingual names, plus place autocomplete.

- **Category:** [[00 - Travel & Maps Index]]
- **Source:** [930m310n/geomelon-mcp](https://github.com/930m310n/geomelon-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Location Services

## What it does
Cities, countries, regions and languages with multilingual names, plus place autocomplete.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "930m310n - geomelon-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
