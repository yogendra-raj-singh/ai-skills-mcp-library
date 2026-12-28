---
type: mcp
category: Media & Entertainment
name: ProjectMakersDE/horizOn-mcp
repo: ProjectMakersDE/horizOn-mcp
official: true
source: https://github.com/ProjectMakersDE/horizOn-mcp
tags: [mcp, media-entertainment]
---

# ProjectMakersDE/horizOn-mcp

> [!info] Small context
> Official server for the horizOn game backend: player auth, leaderboards, cloud saves, remote config, gift codes, crash reports and feedback, docs and quickstarts for Godot, Unity and Unreal, and optional admin tools for the horizOn dashboard.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [ProjectMakersDE/horizOn-mcp](https://github.com/ProjectMakersDE/horizOn-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Gaming

## What it does
Official server for the horizOn game backend: player auth, leaderboards, cloud saves, remote config, gift codes, crash reports and feedback, docs and quickstarts for Godot, Unity and Unreal, and optional admin tools for the horizOn dashboard.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "projectmakersde - horizon-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
