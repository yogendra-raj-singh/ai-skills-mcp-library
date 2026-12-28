---
type: mcp
category: Media & Entertainment
name: frelo/fvc-mcp
repo: frelo/fvc-mcp
official: true
source: https://github.com/frelo/fvc-mcp
tags: [mcp, media-entertainment]
---

# frelo/fvc-mcp

> [!info] Small context
> Search, view and tag a local video library cataloged by Fast Video Cataloger: transcripts, scene thumbnails, visual search, keywords and bins.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [frelo/fvc-mcp](https://github.com/frelo/fvc-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Search, view and tag a local video library cataloged by Fast Video Cataloger: transcripts, scene thumbnails, visual search, keywords and bins.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "frelo - fvc-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
