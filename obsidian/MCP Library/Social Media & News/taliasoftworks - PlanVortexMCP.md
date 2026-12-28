---
type: mcp
category: Social Media & News
name: taliasoftworks/PlanVortexMCP
repo: taliasoftworks/PlanVortexMCP
official: true
source: https://github.com/taliasoftworks/PlanVortexMCP
tags: [mcp, social-media-news]
---

# taliasoftworks/PlanVortexMCP

> [!info] Small context
> Publish and schedule posts on Instagram, Facebook, LinkedIn, TikTok, X, YouTube, Threads, Pinterest, Bluesky and more, answer comments and direct messages, and read per-post metrics and AI content plans through the PlanVortex API.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [taliasoftworks/PlanVortexMCP](https://github.com/taliasoftworks/PlanVortexMCP)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Publish and schedule posts on Instagram, Facebook, LinkedIn, TikTok, X, YouTube, Threads, Pinterest, Bluesky and more, answer comments and direct messages, and read per-post metrics and AI content plans through the PlanVortex API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "taliasoftworks - planvortexmcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
