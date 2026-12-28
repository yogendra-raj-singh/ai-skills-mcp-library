---
type: mcp
category: AI & LLM Tools
name: 0spoon/seamless
repo: 0spoon/seamless
official: false
source: https://github.com/0spoon/seamless
tags: [mcp, ai-llm-tools]
---

# 0spoon/seamless

> [!info] Small context
> Local-first shared memory and task coordination for AI coding agents, stored as Markdown files.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [0spoon/seamless](https://github.com/0spoon/seamless)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Local-first shared memory and task coordination for AI coding agents, stored as Markdown files.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "0spoon - seamless": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
