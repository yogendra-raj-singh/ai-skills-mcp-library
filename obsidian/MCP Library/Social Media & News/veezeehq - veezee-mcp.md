---
type: mcp
category: Social Media & News
name: veezeehq/veezee-mcp
repo: veezeehq/veezee-mcp
official: true
source: https://github.com/veezeehq/veezee-mcp
tags: [mcp, social-media-news]
---

# veezeehq/veezee-mcp

> [!info] Small context
> Real-time LinkedIn, X (Twitter) and Reddit data: profiles, companies, posts, search and sentiment.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [veezeehq/veezee-mcp](https://github.com/veezeehq/veezee-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Real-time LinkedIn, X (Twitter) and Reddit data: profiles, companies, posts, search and sentiment.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "veezeehq - veezee-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
