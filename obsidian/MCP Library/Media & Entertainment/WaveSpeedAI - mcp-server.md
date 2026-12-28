---
type: mcp
category: Media & Entertainment
name: WaveSpeedAI/mcp-server
repo: WaveSpeedAI/mcp-server
official: true
source: https://github.com/WaveSpeedAI/mcp-server
tags: [mcp, media-entertainment]
---

# WaveSpeedAI/mcp-server

> [!info] Small context
> Run image, video, audio and 3D models from the WaveSpeed catalog: model search, schema introspection, local file upload and price quotes before running.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [WaveSpeedAI/mcp-server](https://github.com/WaveSpeedAI/mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Run image, video, audio and 3D models from the WaveSpeed catalog: model search, schema introspection, local file upload and price quotes before running.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "wavespeedai - mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
