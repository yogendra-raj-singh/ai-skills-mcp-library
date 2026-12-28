---
type: mcp
category: Media & Entertainment
name: rendobar/mcp
repo: rendobar/mcp
official: true
source: https://github.com/rendobar/mcp
tags: [mcp, media-entertainment]
---

# rendobar/mcp

> [!info] Small context
> Submit media-processing jobs to the Rendobar API with local file upload: transcode, run raw FFmpeg, burn in captions and add watermarks.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [rendobar/mcp](https://github.com/rendobar/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Submit media-processing jobs to the Rendobar API with local file upload: transcode, run raw FFmpeg, burn in captions and add watermarks.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "rendobar - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
