---
type: mcp
category: Media & Entertainment
name: haljishi/vidwords-mcp
repo: haljishi/vidwords-mcp
official: true
source: https://github.com/haljishi/vidwords-mcp
tags: [mcp, media-entertainment]
---

# haljishi/vidwords-mcp

> [!info] Small context
> Search YouTube video transcripts and frames (slides, charts, on-screen text) and get matching moments with timestamped links and verified citations.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [haljishi/vidwords-mcp](https://github.com/haljishi/vidwords-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Search YouTube video transcripts and frames (slides, charts, on-screen text) and get matching moments with timestamped links and verified citations.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "haljishi - vidwords-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
