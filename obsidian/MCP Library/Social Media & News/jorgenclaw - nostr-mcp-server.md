---
type: mcp
category: Social Media & News
name: jorgenclaw/nostr-mcp-server
repo: jorgenclaw/nostr-mcp-server
official: false
source: https://github.com/jorgenclaw/nostr-mcp-server
tags: [mcp, social-media-news]
---

# jorgenclaw/nostr-mcp-server

> [!info] Small context
> Sign and publish Nostr events, paid per call in sats over Lightning.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [jorgenclaw/nostr-mcp-server](https://github.com/jorgenclaw/nostr-mcp-server)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Sign and publish Nostr events, paid per call in sats over Lightning.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "jorgenclaw - nostr-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
