---
type: mcp
category: Social Media & News
name: checkra1neth/xbird
repo: checkra1neth/xbird-skill
official: false
source: https://github.com/checkra1neth/xbird-skill
tags: [mcp, social-media-news]
---

# checkra1neth/xbird

> [!info] Small context
> Post tweets, search, read timelines, manage engagement and upload media on Twitter/X using browser cookies.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [checkra1neth/xbird](https://github.com/checkra1neth/xbird-skill)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Post tweets, search, read timelines, manage engagement and upload media on Twitter/X using browser cookies.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "checkra1neth - xbird": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
