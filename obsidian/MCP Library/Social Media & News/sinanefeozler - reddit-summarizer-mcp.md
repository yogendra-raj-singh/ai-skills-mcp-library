---
type: mcp
category: Social Media & News
name: sinanefeozler/reddit-summarizer-mcp
repo: sinanefeozler/reddit-summarizer-mcp
official: false
source: https://github.com/sinanefeozler/reddit-summarizer-mcp
tags: [mcp, social-media-news]
---

# sinanefeozler/reddit-summarizer-mcp

> [!info] Small context
> Summarize a user's Reddit homepage or any subreddit from its posts and comments.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [sinanefeozler/reddit-summarizer-mcp](https://github.com/sinanefeozler/reddit-summarizer-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Summarize a user's Reddit homepage or any subreddit from its posts and comments.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sinanefeozler - reddit-summarizer-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
