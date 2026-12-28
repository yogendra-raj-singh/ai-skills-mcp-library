---
type: mcp
category: Productivity & Office
name: EveryPageApp/everypage-mcp
repo: EveryPageApp/everypage-mcp
official: true
source: https://github.com/EveryPageApp/everypage-mcp
tags: [mcp, productivity-office]
---

# EveryPageApp/everypage-mcp

> [!info] Small context
> EveryPage: upload PDFs, create trackable share links and read page-by-page readership analytics (who read, how far, how long).

- **Category:** [[00 - Productivity & Office Index]]
- **Source:** [EveryPageApp/everypage-mcp](https://github.com/EveryPageApp/everypage-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Workplace & Productivity

## What it does
EveryPage: upload PDFs, create trackable share links and read page-by-page readership analytics (who read, how far, how long).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "everypageapp - everypage-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
