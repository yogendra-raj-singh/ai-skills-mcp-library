---
type: mcp
category: Social Media & News
name: Perufitlife/postwire-mcp
repo: Perufitlife/postwire-mcp
official: false
source: https://github.com/Perufitlife/postwire-mcp
tags: [mcp, social-media-news]
---

# Perufitlife/postwire-mcp

> [!info] Small context
> Post to TikTok, Instagram, YouTube, X, LinkedIn, Bluesky, Telegram, Mastodon and Discord through a single tool.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [Perufitlife/postwire-mcp](https://github.com/Perufitlife/postwire-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Post to TikTok, Instagram, YouTube, X, LinkedIn, Bluesky, Telegram, Mastodon and Discord through a single tool.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "perufitlife - postwire-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
