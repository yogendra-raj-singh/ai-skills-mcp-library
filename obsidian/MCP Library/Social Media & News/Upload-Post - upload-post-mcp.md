---
type: mcp
category: Social Media & News
name: Upload-Post/upload-post-mcp
repo: Upload-Post/upload-post-mcp
official: true
source: https://github.com/Upload-Post/upload-post-mcp
tags: [mcp, social-media-news]
---

# Upload-Post/upload-post-mcp

> [!info] Small context
> Publish, schedule and analyze posts on TikTok, Instagram, YouTube, LinkedIn, Facebook, X, Reddit and more via Upload-Post, including comments and DMs.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [Upload-Post/upload-post-mcp](https://github.com/Upload-Post/upload-post-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Publish, schedule and analyze posts on TikTok, Instagram, YouTube, LinkedIn, Facebook, X, Reddit and more via Upload-Post, including comments and DMs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "upload-post - upload-post-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
