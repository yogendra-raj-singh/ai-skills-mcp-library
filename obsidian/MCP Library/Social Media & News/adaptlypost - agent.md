---
type: mcp
category: Social Media & News
name: adaptlypost/agent
repo: adaptlypost/agent
official: true
source: https://github.com/adaptlypost/agent
tags: [mcp, social-media-news]
---

# adaptlypost/agent

> [!info] Small context
> Schedule and cross-post to Instagram, TikTok, YouTube, X, LinkedIn and more, with per-platform captions, bulk scheduling, draft approval and media upload.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [adaptlypost/agent](https://github.com/adaptlypost/agent)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Schedule and cross-post to Instagram, TikTok, YouTube, X, LinkedIn and more, with per-platform captions, bulk scheduling, draft approval and media upload.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "adaptlypost - agent": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
