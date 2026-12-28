---
type: mcp
category: Web Scraping & Automation
name: tinyfish-io/agentql-mcp
repo: tinyfish-io/agentql-mcp
official: true
source: https://github.com/tinyfish-io/agentql-mcp
tags: [mcp, web-scraping-automation]
---

# tinyfish-io/agentql-mcp

> [!info] Small context
> Data extraction with AgentQL.

- **Category:** [[00 - Web Scraping & Automation Index]]
- **Source:** [tinyfish-io/agentql-mcp](https://github.com/tinyfish-io/agentql-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Search & Data Extraction

## What it does
Data extraction with AgentQL.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tinyfish-io - agentql-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
