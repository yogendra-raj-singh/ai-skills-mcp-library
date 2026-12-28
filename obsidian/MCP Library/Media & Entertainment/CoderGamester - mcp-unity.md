---
type: mcp
category: Media & Entertainment
name: CoderGamester/mcp-unity
repo: CoderGamester/mcp-unity
official: false
source: https://github.com/CoderGamester/mcp-unity
tags: [mcp, media-entertainment]
---

# CoderGamester/mcp-unity

> [!info] Small context
> Unity game engine integration for game development.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [CoderGamester/mcp-unity](https://github.com/CoderGamester/mcp-unity)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Unity game engine integration for game development.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "codergamester - mcp-unity": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
