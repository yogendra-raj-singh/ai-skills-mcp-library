---
type: mcp
category: Social Media & News
name: tokportal/tokportal-mcp
repo: tokportal/tokportal-mcp
official: true
source: https://github.com/tokportal/tokportal-mcp
tags: [mcp, social-media-news]
---

# tokportal/tokportal-mcp

> [!info] Small context
> Managed TikTok, Instagram and YouTube accounts run by TokPortal's human account managers, with video upload, scheduling, analytics and webhooks.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [tokportal/tokportal-mcp](https://github.com/tokportal/tokportal-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Managed TikTok, Instagram and YouTube accounts run by TokPortal's human account managers, with video upload, scheduling, analytics and webhooks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tokportal - tokportal-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
