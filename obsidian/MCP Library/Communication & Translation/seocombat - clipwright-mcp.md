---
type: mcp
category: Communication & Translation
name: seocombat/clipwright-mcp
repo: seocombat/clipwright-mcp
official: true
source: https://github.com/seocombat/clipwright-mcp
tags: [mcp, communication-translation]
---

# seocombat/clipwright-mcp

> [!info] Small context
> Make UGC-style video ads without filming: tell your AI assistant what to say and get a vertical clip of a realistic actor saying it, ready for TikTok, Reels or Shorts. Pick or describe an actor, choose a voice from samples, and see the price before rendering. It also makes faceless videos from a script or a short brief. `npx -y @clipwright/mcp-server`

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [seocombat/clipwright-mcp](https://github.com/seocombat/clipwright-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Marketing

## What it does
Make UGC-style video ads without filming: tell your AI assistant what to say and get a vertical clip of a realistic actor saying it, ready for TikTok, Reels or Shorts. Pick or describe an actor, choose a voice from samples, and see the price before rendering. It also makes faceless videos from a script or a short brief. `npx -y @clipwright/mcp-server`

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "seocombat - clipwright-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
