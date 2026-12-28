---
type: mcp
category: Finance & Payments
name: cryptobriefing/gloria-mcp
repo: cryptobriefing/gloria-mcp
official: true
source: https://github.com/cryptobriefing/gloria-mcp
tags: [mcp, finance-payments]
---

# cryptobriefing/gloria-mcp

> [!info] Small context
> AI-curated crypto news: real-time headlines with sentiment analysis, AI-generated recaps, keyword search and ticker summaries.

- **Category:** [[00 - Finance & Payments Index]]
- **Source:** [cryptobriefing/gloria-mcp](https://github.com/cryptobriefing/gloria-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Finance & Fintech

## What it does
AI-curated crypto news: real-time headlines with sentiment analysis, AI-generated recaps, keyword search and ticker summaries.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cryptobriefing - gloria-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
