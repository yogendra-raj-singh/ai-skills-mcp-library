---
type: mcp
category: Communication & Translation
name: Yutarop/ros-mcp
repo: Yutarop/ros-mcp
official: false
source: https://github.com/Yutarop/ros-mcp
tags: [mcp, communication-translation]
---

# Yutarop/ros-mcp

> [!info] Small context
> Control robots with natural language via ROS 2 topics, services and actions.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [Yutarop/ros-mcp](https://github.com/Yutarop/ros-mcp)
- **Official / reference server:** —
- **Listed under:** Developer Tools

## What it does
Control robots with natural language via ROS 2 topics, services and actions.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yutarop - ros-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
