---
type: mcp
category: Social Media & News
name: SocialAPIsHub/mcp-server
repo: SocialAPIsHub/mcp-server
official: true
source: https://github.com/SocialAPIsHub/mcp-server
tags: [mcp, social-media-news]
---

# SocialAPIsHub/mcp-server

> [!info] Small context
> Public Facebook and Instagram data as JSON: pages, posts, comments, groups, Ads Library, Marketplace, profiles and reels. Also hosted at mcp.socialapis.io/mcp.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [SocialAPIsHub/mcp-server](https://github.com/SocialAPIsHub/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Public Facebook and Instagram data as JSON: pages, posts, comments, groups, Ads Library, Marketplace, profiles and reels. Also hosted at mcp.socialapis.io/mcp.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "socialapishub - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
