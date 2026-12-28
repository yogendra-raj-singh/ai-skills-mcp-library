---
type: mcp
category: Social Media & News
name: mambalabsdev/mcp-meta-brand-presence-mapper
repo: mambalabsdev/mcp-meta-brand-presence-mapper
official: false
source: https://github.com/mambalabsdev/mcp-meta-brand-presence-mapper
tags: [mcp, social-media-news]
---

# mambalabsdev/mcp-meta-brand-presence-mapper

> [!info] Small context
> Resolves a company domain to its Instagram, Threads, and Facebook accounts with follower and post counts.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [mambalabsdev/mcp-meta-brand-presence-mapper](https://github.com/mambalabsdev/mcp-meta-brand-presence-mapper)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Resolves a company domain to its Instagram, Threads, and Facebook accounts with follower and post counts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "mambalabsdev - mcp-meta-brand-presence-mapper": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
