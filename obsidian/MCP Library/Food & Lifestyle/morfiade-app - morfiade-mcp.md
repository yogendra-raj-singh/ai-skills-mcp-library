---
type: mcp
category: Food & Lifestyle
name: morfiade-app/morfiade-mcp
repo: morfiade-app/morfiade-mcp
official: true
source: https://github.com/morfiade-app/morfiade-mcp
tags: [mcp, food-lifestyle]
---

# morfiade-app/morfiade-mcp

> [!info] Small context
> Manage local Chrome profiles, each with its own cookies, sessions and proxy: create, launch and stop them, assign and check proxies, tags, notes and trash with restore. Only whitelisted profiles are visible and there is no cookie-reading tool. Requires the Morfiade desktop app (Windows).

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [morfiade-app/morfiade-mcp](https://github.com/morfiade-app/morfiade-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Browser Automation

## What it does
Manage local Chrome profiles, each with its own cookies, sessions and proxy: create, launch and stop them, assign and check proxies, tags, notes and trash with restore. Only whitelisted profiles are visible and there is no cookie-reading tool. Requires the Morfiade desktop app (Windows).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "morfiade-app - morfiade-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
