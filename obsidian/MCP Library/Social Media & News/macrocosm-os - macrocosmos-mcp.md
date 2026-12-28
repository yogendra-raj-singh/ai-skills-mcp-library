---
type: mcp
category: Social Media & News
name: macrocosm-os/macrocosmos-mcp
repo: macrocosm-os/macrocosmos-mcp
official: true
source: https://github.com/macrocosm-os/macrocosmos-mcp
tags: [mcp, social-media-news]
---

# macrocosm-os/macrocosmos-mcp

> [!info] Small context
> Real-time X, Reddit and YouTube data with filtering by search phrase, user and date.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [macrocosm-os/macrocosmos-mcp](https://github.com/macrocosm-os/macrocosmos-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Real-time X, Reddit and YouTube data with filtering by search phrase, user and date.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "macrocosm-os - macrocosmos-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
