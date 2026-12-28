---
type: mcp
category: Smart Home & IoT
name: alexar76/aimarket-plugins
repo: alexar76/aimarket-plugins
official: false
source: https://github.com/alexar76/aimarket-plugins
tags: [mcp, smart-home-iot]
---

# alexar76/aimarket-plugins

> [!info] Small context
> AIMarket Hub plugin that packages AIMarket capabilities as self-hosted MCP servers with a Docker image, manifest and client config.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [alexar76/aimarket-plugins](https://github.com/alexar76/aimarket-plugins)
- **Official / reference server:** —
- **Listed under:** Aggregators

## What it does
AIMarket Hub plugin that packages AIMarket capabilities as self-hosted MCP servers with a Docker image, manifest and client config.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "alexar76 - aimarket-plugins": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
