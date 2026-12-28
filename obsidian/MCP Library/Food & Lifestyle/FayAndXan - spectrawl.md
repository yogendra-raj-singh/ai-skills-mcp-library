---
type: mcp
category: Food & Lifestyle
name: FayAndXan/spectrawl
repo: FayAndXan/spectrawl
official: false
source: https://github.com/FayAndXan/spectrawl
tags: [mcp, food-lifestyle]
---

# FayAndXan/spectrawl

> [!info] Small context
> Unified web layer for agents: multi-engine search including Gemini Grounded Search, stealth browsing, cookie auth and actions across many platforms.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [FayAndXan/spectrawl](https://github.com/FayAndXan/spectrawl)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Unified web layer for agents: multi-engine search including Gemini Grounded Search, stealth browsing, cookie auth and actions across many platforms.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fayandxan - spectrawl": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
