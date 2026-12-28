---
type: mcp
category: Social Media & News
name: anwerj/youtube-uploader-mcp
repo: anwerj/youtube-uploader-mcp
official: false
source: https://github.com/anwerj/youtube-uploader-mcp
tags: [mcp, social-media-news]
---

# anwerj/youtube-uploader-mcp

> [!info] Small context
> Upload videos to YouTube directly from an AI assistant.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [anwerj/youtube-uploader-mcp](https://github.com/anwerj/youtube-uploader-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Upload videos to YouTube directly from an AI assistant.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "anwerj - youtube-uploader-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
