---
type: mcp
category: Media & Entertainment
name: taodock-api/taodock-mcp
repo: taodock-api/taodock-mcp
official: true
source: https://github.com/taodock-api/taodock-mcp
tags: [mcp, media-entertainment]
---

# taodock-api/taodock-mcp

> [!info] Small context
> Discover the image and video models authorized for a Taodock API key, generate images, start and monitor video jobs, and download completed media from local MCP clients.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [taodock-api/taodock-mcp](https://github.com/taodock-api/taodock-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Discover the image and video models authorized for a Taodock API key, generate images, start and monitor video jobs, and download completed media from local MCP clients.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "taodock-api - taodock-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
