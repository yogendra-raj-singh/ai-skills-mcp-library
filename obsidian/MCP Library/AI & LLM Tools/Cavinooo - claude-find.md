---
type: mcp
category: AI & LLM Tools
name: Cavinooo/claude-find
repo: Cavinooo/claude-find
official: false
source: https://github.com/Cavinooo/claude-find
tags: [mcp, ai-llm-tools]
---

# Cavinooo/claude-find

> [!info] Small context
> Retrieve memory from across your Claude Code sessions on demand.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [Cavinooo/claude-find](https://github.com/Cavinooo/claude-find)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Retrieve memory from across your Claude Code sessions on demand.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "cavinooo - claude-find": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
