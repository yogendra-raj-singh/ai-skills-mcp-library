---
type: mcp
category: Social Media & News
name: mambalabsdev/mcp-pinterest-brand-presence-mapper
repo: mambalabsdev/mcp-pinterest-brand-presence-mapper
official: false
source: https://github.com/mambalabsdev/mcp-pinterest-brand-presence-mapper
tags: [mcp, social-media-news]
---

# mambalabsdev/mcp-pinterest-brand-presence-mapper

> [!info] Small context
> Resolves a company domain to its Pinterest business account with exact follower, pin and board counts.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [mambalabsdev/mcp-pinterest-brand-presence-mapper](https://github.com/mambalabsdev/mcp-pinterest-brand-presence-mapper)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Resolves a company domain to its Pinterest business account with exact follower, pin and board counts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-pinterest-brand-presence-mapper": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
