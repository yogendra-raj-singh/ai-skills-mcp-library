---
type: mcp
category: AI & LLM Tools
name: bh-rat/context-awesome
repo: bh-rat/context-awesome
official: false
source: https://github.com/bh-rat/context-awesome
tags: [mcp, ai-llm-tools]
---

# bh-rat/context-awesome

> [!info] Small context
> Search curated awesome lists and fetch the most relevant resources for your agent.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [bh-rat/context-awesome](https://github.com/bh-rat/context-awesome)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Search curated awesome lists and fetch the most relevant resources for your agent.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bh-rat - context-awesome": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
