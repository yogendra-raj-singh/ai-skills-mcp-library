---
type: mcp
category: Social Media & News
name: scrape-badger/scrapebadger-mcp
repo: scrape-badger/scrapebadger-mcp
official: false
source: https://github.com/scrape-badger/scrapebadger-mcp
tags: [mcp, social-media-news]
---

# scrape-badger/scrapebadger-mcp

> [!info] Small context
> Access Twitter/X data, including user profiles, tweets, followers, trends, lists and communities, via the ScrapeBadger API.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [scrape-badger/scrapebadger-mcp](https://github.com/scrape-badger/scrapebadger-mcp)
- **Official / reference server:** —
- **Listed under:** Social Media

## What it does
Access Twitter/X data, including user profiles, tweets, followers, trends, lists and communities, via the ScrapeBadger API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "scrape-badger - scrapebadger-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
