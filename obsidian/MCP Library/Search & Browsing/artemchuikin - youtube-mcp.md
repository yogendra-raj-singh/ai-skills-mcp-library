---
type: mcp
category: Search & Browsing
name: artemchuikin/youtube-mcp
repo: artemchuikin/youtube-mcp
official: true
source: https://github.com/artemchuikin/youtube-mcp
tags: [mcp, search-browsing]
---

# artemchuikin/youtube-mcp

> [!info] Small context
> YouTube transcripts (text, JSON, SRT, VTT, srv3), video and channel search, playlists and large batch jobs.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [artemchuikin/youtube-mcp](https://github.com/artemchuikin/youtube-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
YouTube transcripts (text, JSON, SRT, VTT, srv3), video and channel search, playlists and large batch jobs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "artemchuikin - youtube-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
