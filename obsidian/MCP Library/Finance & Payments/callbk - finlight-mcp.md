---
type: mcp
category: Finance & Payments
name: callbk/finlight-mcp
repo: callbk/finlight-mcp
official: true
source: https://github.com/callbk/finlight-mcp
tags: [mcp, finance-payments]
---

# callbk/finlight-mcp

> [!info] Small context
> Real-time financial news: search by ticker, source, and language, with sentiment scores and tagged company entities.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [callbk/finlight-mcp](https://github.com/callbk/finlight-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
Real-time financial news: search by ticker, source, and language, with sentiment scores and tagged company entities.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "callbk - finlight-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
