---
type: mcp
category: Weather & Environment
name: Sugra-Systems/sugra-api-mcp
repo: Sugra-Systems/sugra-api-mcp
official: true
source: https://github.com/Sugra-Systems/sugra-api-mcp
tags: [mcp, weather-environment]
---

# Sugra-Systems/sugra-api-mcp

> [!info] Small context
> World data from primary sources via the Sugra API: markets, macroeconomics, company fundamentals, government, news, climate, maritime and entity screening.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [Sugra-Systems/sugra-api-mcp](https://github.com/Sugra-Systems/sugra-api-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Data Platforms

## What it does
World data from primary sources via the Sugra API: markets, macroeconomics, company fundamentals, government, news, climate, maritime and entity screening.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sugra-systems - sugra-api-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
