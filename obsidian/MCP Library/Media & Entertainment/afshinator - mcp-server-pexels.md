---
type: mcp
category: Media & Entertainment
name: afshinator/mcp-server-pexels
repo: afshinator/mcp-server-pexels
official: false
source: https://github.com/afshinator/mcp-server-pexels
tags: [mcp, media-entertainment]
---

# afshinator/mcp-server-pexels

> [!info] Small context
> Search Pexels stock images and videos.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [afshinator/mcp-server-pexels](https://github.com/afshinator/mcp-server-pexels)
- **Official / reference server:** —
- **Listed under:** Multimedia Process

## What it does
Search Pexels stock images and videos.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "afshinator - mcp-server-pexels": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
