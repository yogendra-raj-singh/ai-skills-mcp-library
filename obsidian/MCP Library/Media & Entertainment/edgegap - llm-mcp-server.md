---
type: mcp
category: Media & Entertainment
name: edgegap/llm-mcp-server
repo: edgegap/llm-mcp-server
official: true
source: https://github.com/edgegap/llm-mcp-server
tags: [mcp, media-entertainment]
---

# edgegap/llm-mcp-server

> [!info] Small context
> Host multiplayer game servers on Edgegap: validate and register server containers, deploy dedicated servers near players, read logs and metrics, generate matchmaker configs, manage relays, and load tested agent skills for Unity, Unreal, Godot, Colyseus, Nakama and web games. Dry runs and guardrails on every write.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [edgegap/llm-mcp-server](https://github.com/edgegap/llm-mcp-server)
- **Official / reference server:** ✅ yes
- **Listed under:** Gaming

## What it does
Host multiplayer game servers on Edgegap: validate and register server containers, deploy dedicated servers near players, read logs and metrics, generate matchmaker configs, manage relays, and load tested agent skills for Unity, Unreal, Godot, Colyseus, Nakama and web games. Dry runs and guardrails on every write.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "edgegap - llm-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
