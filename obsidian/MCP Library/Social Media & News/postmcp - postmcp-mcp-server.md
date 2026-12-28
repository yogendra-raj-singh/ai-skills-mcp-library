---
type: mcp
category: Social Media & News
name: postmcp/postmcp-mcp-server
repo: postmcp/postmcp-mcp-server
official: true
source: https://github.com/postmcp/postmcp-mcp-server
tags: [mcp, social-media-news]
---

# postmcp/postmcp-mcp-server

> [!info] Small context
> Publish and schedule posts to LinkedIn, X, Facebook, Instagram, Threads, Bluesky and YouTube Shorts, with preflight checks, brand kits and image generation.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [postmcp/postmcp-mcp-server](https://github.com/postmcp/postmcp-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Publish and schedule posts to LinkedIn, X, Facebook, Instagram, Threads, Bluesky and YouTube Shorts, with preflight checks, brand kits and image generation.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "postmcp - postmcp-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
