---
type: mcp
category: Media & Entertainment
name: butterlatte-zhang/unity-ai-bridge
repo: butterlatte-zhang/unity-ai-bridge
official: false
source: https://github.com/butterlatte-zhang/unity-ai-bridge
tags: [mcp, media-entertainment]
---

# butterlatte-zhang/unity-ai-bridge

> [!info] Small context
> Control the Unity Editor from AI coding tools via file-based IPC.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [butterlatte-zhang/unity-ai-bridge](https://github.com/butterlatte-zhang/unity-ai-bridge)
- **Official / reference server:** —
- **Listed under:** Gaming

## What it does
Control the Unity Editor from AI coding tools via file-based IPC.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "butterlatte-zhang - unity-ai-bridge": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
