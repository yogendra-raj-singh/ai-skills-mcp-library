---
type: mcp
category: AI & LLM Tools
name: pathrule/mcp
repo: pathrule/mcp
official: false
source: https://github.com/pathrule/mcp
tags: [mcp, ai-llm-tools]
---

# pathrule/mcp

> [!info] Small context
> Path-scoped team memories, rules and skills for coding agents from Pathrule workspaces.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [pathrule/mcp](https://github.com/pathrule/mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Path-scoped team memories, rules and skills for coding agents from Pathrule workspaces.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pathrule - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
