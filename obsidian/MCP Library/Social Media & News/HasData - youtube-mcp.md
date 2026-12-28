---
type: mcp
category: Social Media & News
name: HasData/youtube-mcp
repo: HasData/youtube-mcp
official: false
source: https://github.com/HasData/youtube-mcp
tags: [mcp, social-media-news]
---

# HasData/youtube-mcp

> [!info] Small context
> YouTube search, video and channel data and transcripts as JSON.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [HasData/youtube-mcp](https://github.com/HasData/youtube-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
YouTube search, video and channel data and transcripts as JSON.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hasdata - youtube-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
