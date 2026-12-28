---
type: mcp
category: AI & LLM Tools
name: nazar256/memheaven
repo: nazar256/memheaven
official: false
source: https://github.com/nazar256/memheaven
tags: [mcp, ai-llm-tools]
---

# nazar256/memheaven

> [!info] Small context
> Self-hosted, remotely accessible shared long-term memory for AI agents.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [nazar256/memheaven](https://github.com/nazar256/memheaven)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Self-hosted, remotely accessible shared long-term memory for AI agents.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "nazar256 - memheaven": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
