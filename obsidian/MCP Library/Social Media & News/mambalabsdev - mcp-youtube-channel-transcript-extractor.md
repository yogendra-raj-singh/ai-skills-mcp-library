---
type: mcp
category: Social Media & News
name: mambalabsdev/mcp-youtube-channel-transcript-extractor
repo: mambalabsdev/mcp-youtube-channel-transcript-extractor
official: false
source: https://github.com/mambalabsdev/mcp-youtube-channel-transcript-extractor
tags: [mcp, social-media-news]
---

# mambalabsdev/mcp-youtube-channel-transcript-extractor

> [!info] Small context
> Resolves a company domain or YouTube handle to the channel with subscriber count and channel metadata.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [mambalabsdev/mcp-youtube-channel-transcript-extractor](https://github.com/mambalabsdev/mcp-youtube-channel-transcript-extractor)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Resolves a company domain or YouTube handle to the channel with subscriber count and channel metadata.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-youtube-channel-transcript-extractor": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
