---
type: mcp
category: Weather & Environment
name: DappierAI/dappier-mcp
repo: DappierAI/dappier-mcp
official: false
source: https://github.com/DappierAI/dappier-mcp
tags: [mcp, weather-environment]
---

# DappierAI/dappier-mcp

> [!info] Small context
> Real-time web search and premium data from media brands via Dappier: news, financial markets, sports, entertainment, weather and more.

- **Category:** [[00 - Weather & Environment Index]]
- **Source:** [DappierAI/dappier-mcp](https://github.com/DappierAI/dappier-mcp)
- **Official / reference server:** —
- **Listed under:** Search & Data Extraction

## What it does
Real-time web search and premium data from media brands via Dappier: news, financial markets, sports, entertainment, weather and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "dappierai - dappier-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
