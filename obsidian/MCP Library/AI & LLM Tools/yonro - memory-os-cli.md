---
type: mcp
category: AI & LLM Tools
name: yonro/memory-os-cli
repo: yonro/memory-os-cli
official: false
source: https://github.com/yonro/memory-os-cli
tags: [mcp, ai-llm-tools]
---

# yonro/memory-os-cli

> [!info] Small context
> XMemo: user-owned agent memory to save, search, recall and manage scoped memories across AI tools.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [yonro/memory-os-cli](https://github.com/yonro/memory-os-cli)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
XMemo: user-owned agent memory to save, search, recall and manage scoped memories across AI tools.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "yonro - memory-os-cli": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
