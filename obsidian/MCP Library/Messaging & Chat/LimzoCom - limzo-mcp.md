---
type: mcp
category: Messaging & Chat
name: LimzoCom/limzo-mcp
repo: LimzoCom/limzo-mcp
official: true
source: https://github.com/LimzoCom/limzo-mcp
tags: [mcp, messaging-chat]
---

# LimzoCom/limzo-mcp

> [!info] Small context
> Read-only stats for public Telegram groups tracked by the Limzo anti-spam bot: leaderboards, activity trends, member levels and moderation summaries.

- **Category:** [[00 - Messaging & Chat Index]]
- **Source:** [LimzoCom/limzo-mcp](https://github.com/LimzoCom/limzo-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Communication

## What it does
Read-only stats for public Telegram groups tracked by the Limzo anti-spam bot: leaderboards, activity trends, member levels and moderation summaries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "limzocom - limzo-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
