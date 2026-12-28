---
type: mcp
category: Media & Entertainment
name: apancyborg/appsgolem-mcp
repo: apancyborg/appsgolem-mcp
official: true
source: https://github.com/apancyborg/appsgolem-mcp
tags: [mcp, media-entertainment]
---

# apancyborg/appsgolem-mcp

> [!info] Small context
> Cut clips from YouTube videos via the AppsGolem API in a chosen format and quality, and get a direct download URL.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [apancyborg/appsgolem-mcp](https://github.com/apancyborg/appsgolem-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Cut clips from YouTube videos via the AppsGolem API in a chosen format and quality, and get a direct download URL.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "apancyborg - appsgolem-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
