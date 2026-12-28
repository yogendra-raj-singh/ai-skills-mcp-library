---
type: mcp
category: Local System & Desktop
name: suleyman416/mcp-applemusic
repo: suleyman416/mcp-applemusic
official: false
source: https://github.com/suleyman416/mcp-applemusic
tags: [mcp, local-system-desktop]
---

# suleyman416/mcp-applemusic

> [!info] Small context
> Apple Music control on macOS: DJ daemon and energy mixes, multi-room AirPlay, Spotify and M3U playlist import, listening journal and Apple Replay analytics.

- **Category:** [[00 - Local System & Desktop Index]]
- **Source:** [suleyman416/mcp-applemusic](https://github.com/suleyman416/mcp-applemusic)
- **Official / reference server:** —
- **Listed under:** OS Automation

## What it does
Apple Music control on macOS: DJ daemon and energy mixes, multi-room AirPlay, Spotify and M3U playlist import, listening journal and Apple Replay analytics.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "suleyman416 - mcp-applemusic": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
