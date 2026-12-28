---
type: mcp
category: AI & LLM Tools
name: tenequm/pond
repo: tenequm/pond
official: false
source: https://github.com/tenequm/pond
tags: [mcp, ai-llm-tools]
---

# tenequm/pond

> [!info] Small context
> Lossless archive and search for AI agent sessions across clients.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [tenequm/pond](https://github.com/tenequm/pond)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Lossless archive and search for AI agent sessions across clients.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "tenequm - pond": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
