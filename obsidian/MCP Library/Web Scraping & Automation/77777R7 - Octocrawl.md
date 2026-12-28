---
type: mcp
category: Web Scraping & Automation
name: 77777R7/Octocrawl
repo: 77777R7/Octocrawl
official: true
source: https://github.com/77777R7/Octocrawl
tags: [mcp, web-scraping-automation]
---

# 77777R7/Octocrawl

> [!info] Small context
> Web scraping for AI agents: scrape, map, crawl and batch public pages into Markdown, tables and JSON, each with an Evidence Record (final URL, HTTP status, robots.txt decision, content hashes); a blocked or empty page comes back with the reason. Hosted at `https://mcp.octocrawl.dev/mcp` or local via `npx -y @octocrawl/mcp`. [Setup](https://octocrawl.dev/docs/connect-mcp/?utm_source=awesome-mcp-servers&utm_medium=listing).

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [77777R7/Octocrawl](https://github.com/77777R7/Octocrawl)
- **Official / reference server:** ✅ yes
- **Listed under:** Browser Automation

## What it does
Web scraping for AI agents: scrape, map, crawl and batch public pages into Markdown, tables and JSON, each with an Evidence Record (final URL, HTTP status, robots.txt decision, content hashes); a blocked or empty page comes back with the reason. Hosted at `https://mcp.octocrawl.dev/mcp` or local via `npx -y @octocrawl/mcp`. [Setup](https://octocrawl.dev/docs/connect-mcp/?utm_source=awesome-mcp-servers&utm_medium=listing).

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "77777r7 - octocrawl": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
