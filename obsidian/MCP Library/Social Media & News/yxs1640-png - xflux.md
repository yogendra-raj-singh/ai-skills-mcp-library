---
type: mcp
category: Social Media & News
name: yxs1640-png/xflux
repo: yxs1640-png/xflux
official: false
source: https://github.com/yxs1640-png/xflux
tags: [mcp, social-media-news]
---

# yxs1640-png/xflux

> [!info] Small context
> Read-only X/Twitter API for agents: search, timelines, profiles, Smart Money. npm `@xflux/xflux-mcp-server`. Not for posting.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [yxs1640-png/xflux](https://github.com/yxs1640-png/xflux)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Read-only X/Twitter API for agents: search, timelines, profiles, Smart Money. npm `@xflux/xflux-mcp-server`. Not for posting.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yxs1640-png - xflux": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
