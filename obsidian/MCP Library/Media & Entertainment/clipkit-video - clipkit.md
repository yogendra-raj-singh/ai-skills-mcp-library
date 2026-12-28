---
type: mcp
category: Media & Entertainment
name: clipkit-video/clipkit
repo: clipkit-video/clipkit
official: true
source: https://github.com/clipkit-video/clipkit
tags: [mcp, media-entertainment]
---

# clipkit-video/clipkit

> [!info] Small context
> Compose motion-graphics videos from a single JSON document: author, validate and preview frames, add captions and promo templates, and render MP4s on GPU.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [clipkit-video/clipkit](https://github.com/clipkit-video/clipkit)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Compose motion-graphics videos from a single JSON document: author, validate and preview frames, add captions and promo templates, and render MP4s on GPU.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "clipkit-video - clipkit": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
