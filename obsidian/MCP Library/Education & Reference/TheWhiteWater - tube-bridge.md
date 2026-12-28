---
type: mcp
category: Education & Reference
name: TheWhiteWater/tube-bridge
repo: TheWhiteWater/tube-bridge
official: false
source: https://github.com/TheWhiteWater/tube-bridge
tags: [mcp, education-reference]
---

# TheWhiteWater/tube-bridge

> [!info] Small context
> Self-hosted YouTube research: video and channel search, transcripts, comments, playlists, timestamped frames and private local semantic corpora.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [TheWhiteWater/tube-bridge](https://github.com/TheWhiteWater/tube-bridge)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Self-hosted YouTube research: video and channel search, transcripts, comments, playlists, timestamped frames and private local semantic corpora.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thewhitewater - tube-bridge": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
