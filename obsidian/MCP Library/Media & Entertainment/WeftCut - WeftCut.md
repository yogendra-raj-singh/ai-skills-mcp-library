---
type: mcp
category: Media & Entertainment
name: WeftCut/WeftCut
repo: WeftCut/WeftCut
official: true
source: https://github.com/WeftCut/WeftCut
tags: [mcp, media-entertainment]
---

# WeftCut/WeftCut

> [!info] Small context
> Drive the WeftCut desktop video editor: trim and split clips, keyframes, effects, captions, audio mixing, markers and export, with live edits and dry runs.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [WeftCut/WeftCut](https://github.com/WeftCut/WeftCut)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Drive the WeftCut desktop video editor: trim and split clips, keyframes, effects, captions, audio mixing, markers and export, with live edits and dry runs.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "weftcut - weftcut": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
