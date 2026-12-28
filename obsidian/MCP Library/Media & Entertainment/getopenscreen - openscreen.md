---
type: mcp
category: Media & Entertainment
name: getopenscreen/openscreen
repo: getopenscreen/openscreen
official: true
source: https://github.com/getopenscreen/openscreen
tags: [mcp, media-entertainment]
---

# getopenscreen/openscreen

> [!info] Small context
> Free, open-source screen recorder and video editor that agents drive over stdio (the desktop app's own executable started with `mcp`): record the screen, trim, zoom, caption, annotate and export demo videos, and add custom WGSL shader effects that export exactly as previewed.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [getopenscreen/openscreen](https://github.com/getopenscreen/openscreen)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Free, open-source screen recorder and video editor that agents drive over stdio (the desktop app's own executable started with `mcp`): record the screen, trim, zoom, caption, annotate and export demo videos, and add custom WGSL shader effects that export exactly as previewed.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "getopenscreen - openscreen": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
