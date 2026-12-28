---
type: mcp
category: Media & Entertainment
name: NAJEMWEHBE/unreal-ai-connection
repo: NAJEMWEHBE/unreal-ai-connection
official: false
source: https://github.com/NAJEMWEHBE/unreal-ai-connection
tags: [mcp, media-entertainment]
---

# NAJEMWEHBE/unreal-ai-connection

> [!info] Small context
> Unreal Engine 5.7 editor automation via a native plugin and local TCP bridge.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [NAJEMWEHBE/unreal-ai-connection](https://github.com/NAJEMWEHBE/unreal-ai-connection)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Unreal Engine 5.7 editor automation via a native plugin and local TCP bridge.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "najemwehbe - unreal-ai-connection": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
