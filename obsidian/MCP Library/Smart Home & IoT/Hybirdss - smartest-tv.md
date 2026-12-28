---
type: mcp
category: Smart Home & IoT
name: Hybirdss/smartest-tv
repo: Hybirdss/smartest-tv
official: false
source: https://github.com/Hybirdss/smartest-tv
tags: [mcp, smart-home-iot]
---

# Hybirdss/smartest-tv

> [!info] Small context
> Control LG, Samsung, Android TV and Roku smart TVs: play Netflix, YouTube and Spotify content by name, cast URLs, scene presets and multi-TV sync.

- **Category:** [[00 - Smart Home & IoT Index]]
- **Source:** [Hybirdss/smartest-tv](https://github.com/Hybirdss/smartest-tv)
- **Official / reference server:** —
- **Listed under:** Home Automation

## What it does
Control LG, Samsung, Android TV and Roku smart TVs: play Netflix, YouTube and Spotify content by name, cast URLs, scene presets and multi-TV sync.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "hybirdss - smartest-tv": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
