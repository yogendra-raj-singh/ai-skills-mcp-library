---
type: mcp
category: Developer Tools & Git
name: ConfigCat/mcp-server
repo: configcat/mcp-server
official: true
source: https://github.com/configcat/mcp-server
tags: [mcp, developer-tools-git]
---

# ConfigCat/mcp-server

> [!info] Small context
> ConfigCat feature flag platform: manage feature flags, configs, environments, products and organizations.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [ConfigCat/mcp-server](https://github.com/configcat/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
ConfigCat feature flag platform: manage feature flags, configs, environments, products and organizations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "configcat - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
