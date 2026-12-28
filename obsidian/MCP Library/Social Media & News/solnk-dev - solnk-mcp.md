---
type: mcp
category: Social Media & News
name: solnk-dev/solnk-mcp
repo: solnk-dev/solnk-mcp
official: true
source: https://github.com/solnk-dev/solnk-mcp
tags: [mcp, social-media-news]
---

# solnk-dev/solnk-mcp

> [!info] Small context
> Publish and schedule content via Solnk to X, Instagram, TikTok, YouTube, LinkedIn and more, with drafts, media upload and post analytics.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [solnk-dev/solnk-mcp](https://github.com/solnk-dev/solnk-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Publish and schedule content via Solnk to X, Instagram, TikTok, YouTube, LinkedIn and more, with drafts, media upload and post analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "solnk-dev - solnk-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
