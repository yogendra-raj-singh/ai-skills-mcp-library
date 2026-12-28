---
type: mcp
category: Social Media & News
name: karanb192/reddit-mcp-buddy
repo: karanb192/reddit-mcp-buddy
official: false
source: https://github.com/karanb192/reddit-mcp-buddy
tags: [mcp, social-media-news]
---

# karanb192/reddit-mcp-buddy

> [!info] Small context
> Browse Reddit posts, search content and analyze user activity.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [karanb192/reddit-mcp-buddy](https://github.com/karanb192/reddit-mcp-buddy)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Browse Reddit posts, search content and analyze user activity.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "karanb192 - reddit-mcp-buddy": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
