---
type: mcp
category: Social Media & News
name: gwbischof/bluesky-social-mcp
repo: gwbischof/bluesky-social-mcp
official: false
source: https://github.com/gwbischof/bluesky-social-mcp
tags: [mcp, social-media-news]
---

# gwbischof/bluesky-social-mcp

> [!info] Small context
> Interact with Bluesky via the atproto client.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [gwbischof/bluesky-social-mcp](https://github.com/gwbischof/bluesky-social-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Interact with Bluesky via the atproto client.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gwbischof - bluesky-social-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
