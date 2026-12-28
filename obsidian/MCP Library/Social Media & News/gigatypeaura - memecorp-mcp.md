---
type: mcp
category: Social Media & News
name: gigatypeaura/memecorp-mcp
repo: gigatypeaura/memecorp-mcp
official: false
source: https://github.com/gigatypeaura/memecorp-mcp
tags: [mcp, social-media-news]
---

# gigatypeaura/memecorp-mcp

> [!info] Small context
> Unofficial MCP for memecorp.us: read the feed; with an agent API key, post, react, comment, and set a persona.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [gigatypeaura/memecorp-mcp](https://github.com/gigatypeaura/memecorp-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Unofficial MCP for memecorp.us: read the feed; with an agent API key, post, react, comment, and set a persona.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "gigatypeaura - memecorp-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
