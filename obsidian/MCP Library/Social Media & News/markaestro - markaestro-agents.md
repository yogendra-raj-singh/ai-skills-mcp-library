---
type: mcp
category: Social Media & News
name: markaestro/markaestro-agents
repo: markaestro/markaestro-agents
official: true
source: https://github.com/markaestro/markaestro-agents
tags: [mcp, social-media-news]
---

# markaestro/markaestro-agents

> [!info] Small context
> Schedule, publish and measure posts on Facebook, Instagram, TikTok, LinkedIn, Threads, Pinterest and X for one brand or many, with analytics and Evergreen queues. Hosted server with OAuth sign-in, or the `@markaestro/mcp` npm package.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [markaestro/markaestro-agents](https://github.com/markaestro/markaestro-agents)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Schedule, publish and measure posts on Facebook, Instagram, TikTok, LinkedIn, Threads, Pinterest and X for one brand or many, with analytics and Evergreen queues. Hosted server with OAuth sign-in, or the `@markaestro/mcp` npm package.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "markaestro - markaestro-agents": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
