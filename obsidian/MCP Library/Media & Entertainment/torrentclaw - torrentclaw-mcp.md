---
type: mcp
category: Media & Entertainment
name: torrentclaw/torrentclaw-mcp
repo: torrentclaw/torrentclaw-mcp
official: true
source: https://github.com/torrentclaw/torrentclaw-mcp
tags: [mcp, media-entertainment]
---

# torrentclaw/torrentclaw-mcp

> [!info] Small context
> Search and discover movies and TV shows with torrent links, quality scoring, streaming availability and cast/crew metadata.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [torrentclaw/torrentclaw-mcp](https://github.com/torrentclaw/torrentclaw-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Search and discover movies and TV shows with torrent links, quality scoring, streaming availability and cast/crew metadata.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "torrentclaw - torrentclaw-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
