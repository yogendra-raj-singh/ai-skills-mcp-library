---
type: mcp
category: Finance & Payments
name: makeev/alphai-mcp
repo: makeev/alphai-mcp
official: true
source: https://github.com/makeev/alphai-mcp
tags: [mcp, finance-payments]
---

# makeev/alphai-mcp

> [!info] Small context
> AI-enriched financial news: full-text and ticker search, trending feeds, SEC Form 4 insider transactions and per-ticker analysis with relevance scores.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [makeev/alphai-mcp](https://github.com/makeev/alphai-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
AI-enriched financial news: full-text and ticker search, trending feeds, SEC Form 4 insider transactions and per-ticker analysis with relevance scores.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "makeev - alphai-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
