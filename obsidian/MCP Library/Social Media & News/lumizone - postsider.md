---
type: mcp
category: Social Media & News
name: lumizone/postsider
repo: lumizone/postsider
official: true
source: https://github.com/lumizone/postsider
tags: [mcp, social-media-news]
---

# lumizone/postsider

> [!info] Small context
> Schedule and publish across 33 social media connectors, with draft approvals, analytics, media, notifications and an emergency publishing pause. Install: `npx -y @postsider/mcp`.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [lumizone/postsider](https://github.com/lumizone/postsider)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Schedule and publish across 33 social media connectors, with draft approvals, analytics, media, notifications and an emergency publishing pause. Install: `npx -y @postsider/mcp`.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "lumizone - postsider": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
