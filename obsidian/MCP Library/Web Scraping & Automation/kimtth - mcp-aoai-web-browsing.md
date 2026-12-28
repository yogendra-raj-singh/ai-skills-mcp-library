---
type: mcp
category: Web Scraping & Automation
name: kimtth/mcp-aoai-web-browsing
repo: kimtth/mcp-aoai-web-browsing
official: false
source: https://github.com/kimtth/mcp-aoai-web-browsing
tags: [mcp, web-scraping-automation]
---

# kimtth/mcp-aoai-web-browsing

> [!info] Small context
> Minimal MCP server and client implementation using Azure OpenAI and Playwright.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [kimtth/mcp-aoai-web-browsing](https://github.com/kimtth/mcp-aoai-web-browsing)
- **Official / reference server:** —
- **Listed under:** Browser Automation

## What it does
Minimal MCP server and client implementation using Azure OpenAI and Playwright.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "kimtth - mcp-aoai-web-browsing": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
