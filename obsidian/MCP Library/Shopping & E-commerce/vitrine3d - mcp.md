---
type: mcp
category: Shopping & E-commerce
name: vitrine3d/mcp
repo: vitrine3d/mcp
official: false
source: https://github.com/vitrine3d/mcp
tags: [mcp, shopping-e-commerce]
---

# vitrine3d/mcp

> [!info] Small context
> 3D product viewer platform: upload GLB models, style scenes with lighting, camera and backgrounds, and embed them on websites.

- **Category:** [[00 - Shopping & E-commerce Index]]
- **Source:** [vitrine3d/mcp](https://github.com/vitrine3d/mcp)
- **Official / reference server:** —
- **Listed under:** E-Commerce

## What it does
3D product viewer platform: upload GLB models, style scenes with lighting, camera and backgrounds, and embed them on websites.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "vitrine3d - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
