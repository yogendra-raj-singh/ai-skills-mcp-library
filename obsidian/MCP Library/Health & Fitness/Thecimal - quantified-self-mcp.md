---
type: mcp
category: Health & Fitness
name: Thecimal/quantified-self-mcp
repo: Thecimal/quantified-self-mcp
official: false
source: https://github.com/Thecimal/quantified-self-mcp
tags: [mcp, health-fitness]
---

# Thecimal/quantified-self-mcp

> [!info] Small context
> Query personal health and finance data stored in local SQLite files, without any cloud service.

- **Category:** [[00 - Health & Fitness Index]]
- **Source:** [Thecimal/quantified-self-mcp](https://github.com/Thecimal/quantified-self-mcp)
- **Official / reference server:** —
- **Listed under:** Health & Wellness

## What it does
Query personal health and finance data stored in local SQLite files, without any cloud service.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "thecimal - quantified-self-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
