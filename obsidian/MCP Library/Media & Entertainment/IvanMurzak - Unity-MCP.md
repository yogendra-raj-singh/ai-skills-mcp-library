---
type: mcp
category: Media & Entertainment
name: IvanMurzak/Unity-MCP
repo: IvanMurzak/Unity-MCP
official: false
source: https://github.com/IvanMurzak/Unity-MCP
tags: [mcp, media-entertainment]
---

# IvanMurzak/Unity-MCP

> [!info] Small context
> Integration for the Unity Editor and for games built with Unity.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Integration for the Unity Editor and for games built with Unity.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ivanmurzak - unity-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
