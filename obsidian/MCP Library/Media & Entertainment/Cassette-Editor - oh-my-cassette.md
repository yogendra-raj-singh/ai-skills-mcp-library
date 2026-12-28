---
type: mcp
category: Media & Entertainment
name: Cassette-Editor/oh-my-cassette
repo: Cassette-Editor/oh-my-cassette
official: true
source: https://github.com/Cassette-Editor/oh-my-cassette
tags: [mcp, media-entertainment]
---

# Cassette-Editor/oh-my-cassette

> [!info] Small context
> Turn raw clips into a finished cut through chat.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [Cassette-Editor/oh-my-cassette](https://github.com/Cassette-Editor/oh-my-cassette)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Turn raw clips into a finished cut through chat.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cassette-editor - oh-my-cassette": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
