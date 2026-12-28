---
type: mcp
category: Search & Browsing
name: MKirovBG/scribefy-mcp
repo: MKirovBG/scribefy-mcp
official: true
source: https://github.com/MKirovBG/scribefy-mcp
tags: [mcp, search-browsing]
---

# MKirovBG/scribefy-mcp

> [!info] Small context
> Extract timestamped YouTube transcripts, plus video search, metadata and related videos.

- **Category:** [[00 - Search & Browsing Index]]
- **Source:** [MKirovBG/scribefy-mcp](https://github.com/MKirovBG/scribefy-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Extract timestamped YouTube transcripts, plus video search, metadata and related videos.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mkirovbg - scribefy-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
