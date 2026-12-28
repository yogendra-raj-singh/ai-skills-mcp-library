---
type: mcp
category: Media & Entertainment
name: mutonby/openshorts
repo: mutonby/openshorts
official: true
source: https://github.com/mutonby/openshorts
tags: [mcp, media-entertainment]
---

# mutonby/openshorts

> [!info] Small context
> Turn long videos into vertical shorts: moment detection, face-tracked 9:16 reframing, captions, dubbing and publishing to TikTok, Instagram and YouTube.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [mutonby/openshorts](https://github.com/mutonby/openshorts)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Turn long videos into vertical shorts: moment detection, face-tracked 9:16 reframing, captions, dubbing and publishing to TikTok, Instagram and YouTube.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mutonby - openshorts": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
