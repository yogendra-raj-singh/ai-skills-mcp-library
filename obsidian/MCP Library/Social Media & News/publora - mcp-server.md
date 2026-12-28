---
type: mcp
category: Social Media & News
name: publora/mcp-server
repo: publora/mcp-server
official: true
source: https://github.com/publora/mcp-server
tags: [mcp, social-media-news]
---

# publora/mcp-server

> [!info] Small context
> Schedule and publish posts via Publora to X, LinkedIn, Instagram, Threads, TikTok, YouTube and more, with media upload and LinkedIn analytics.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [publora/mcp-server](https://github.com/publora/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Schedule and publish posts via Publora to X, LinkedIn, Instagram, Threads, TikTok, YouTube and more, with media upload and LinkedIn analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "publora - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
