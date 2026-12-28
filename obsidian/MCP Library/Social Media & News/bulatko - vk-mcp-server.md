---
type: mcp
category: Social Media & News
name: bulatko/vk-mcp-server
repo: bulatko/vk-mcp-server
official: false
source: https://github.com/bulatko/vk-mcp-server
tags: [mcp, social-media-news]
---

# bulatko/vk-mcp-server

> [!info] Small context
> Access the VK (VKontakte) social network API: users, walls, groups, friends, newsfeed, photos and community stats.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [bulatko/vk-mcp-server](https://github.com/bulatko/vk-mcp-server)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Access the VK (VKontakte) social network API: users, walls, groups, friends, newsfeed, photos and community stats.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bulatko - vk-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
