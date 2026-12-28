---
type: mcp
category: Social Media & News
name: arslan2012/qpost-mcp
repo: arslan2012/qpost-mcp
official: true
source: https://github.com/arslan2012/qpost-mcp
tags: [mcp, social-media-news]
---

# arslan2012/qpost-mcp

> [!info] Small context
> Video-first publishing: schedule, publish, update, delete and retry video and image posts on YouTube, TikTok and Instagram.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [arslan2012/qpost-mcp](https://github.com/arslan2012/qpost-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Video-first publishing: schedule, publish, update, delete and retry video and image posts on YouTube, TikTok and Instagram.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "arslan2012 - qpost-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
