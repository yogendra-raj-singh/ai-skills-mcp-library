---
type: mcp
category: Media & Entertainment
name: ananddtyagi/gif-creator-mcp
repo: ananddtyagi/gif-creator-mcp
official: false
source: https://github.com/ananddtyagi/gif-creator-mcp/tree/main
tags: [mcp, media-entertainment]
---

# ananddtyagi/gif-creator-mcp

> [!info] Small context
> Create GIFs from videos.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [ananddtyagi/gif-creator-mcp](https://github.com/ananddtyagi/gif-creator-mcp/tree/main)
- **Official / reference server:** —
- **Listed under:** Multimedia Process

## What it does
Create GIFs from videos.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ananddtyagi - gif-creator-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
