---
type: mcp
category: AI & LLM Tools
name: upstash/context7
repo: upstash/context7
official: false
source: https://github.com/upstash/context7
tags: [mcp, ai-llm-tools]
---

# upstash/context7

> [!info] Small context
> Up-to-date code documentation for LLMs and AI code editors.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [upstash/context7](https://github.com/upstash/context7)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Up-to-date code documentation for LLMs and AI code editors.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "upstash - context7": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
