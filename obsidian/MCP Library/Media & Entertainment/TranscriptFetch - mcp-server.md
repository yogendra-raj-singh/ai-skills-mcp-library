---
type: mcp
category: Media & Entertainment
name: TranscriptFetch/mcp-server
repo: TranscriptFetch/mcp-server
official: true
source: https://github.com/TranscriptFetch/mcp-server
tags: [mcp, media-entertainment]
---

# TranscriptFetch/mcp-server

> [!info] Small context
> Transcripts from YouTube, TikTok, Instagram and podcasts, plus YouTube search and channel and playlist listing.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [TranscriptFetch/mcp-server](https://github.com/TranscriptFetch/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Transcripts from YouTube, TikTok, Instagram and podcasts, plus YouTube search and channel and playlist listing.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "transcriptfetch - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
