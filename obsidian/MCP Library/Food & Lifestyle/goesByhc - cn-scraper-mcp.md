---
type: mcp
category: Food & Lifestyle
name: goesByhc/cn-scraper-mcp
repo: goesByhc/cn-scraper-mcp
official: false
source: https://github.com/goesByhc/cn-scraper-mcp
tags: [mcp, food-lifestyle]
---

# goesByhc/cn-scraper-mcp

> [!info] Small context
> Search and extract data from Chinese platforms including Taobao, JD, Xiaohongshu, Zhihu, Weibo, Bilibili, Douban and Dianping, with local cookie storage.

- **Category:** [[00 - Food & Lifestyle Index]]
- **Source:** [goesByhc/cn-scraper-mcp](https://github.com/goesByhc/cn-scraper-mcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Search and extract data from Chinese platforms including Taobao, JD, Xiaohongshu, Zhihu, Weibo, Bilibili, Douban and Dianping, with local cookie storage.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "goesbyhc - cn-scraper-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
