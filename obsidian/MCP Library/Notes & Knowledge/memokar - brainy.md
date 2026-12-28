---
type: mcp
category: Notes & Knowledge
name: memokar/brainy
repo: memokar/brainy
official: true
source: https://github.com/memokar/brainy
tags: [mcp, notes-knowledge]
---

# memokar/brainy

> [!info] Small context
> Self-hosted shared brain for multiple agents: Git-versioned Markdown knowledge plus a task queue with atomic claims, per-space ACL, audit log and human approval, so Claude, ChatGPT and other agents can hand work to each other.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [memokar/brainy](https://github.com/memokar/brainy)
- **Official / reference server:** ✅ yes
- **Listed under:** Knowledge & Memory

## What it does
Self-hosted shared brain for multiple agents: Git-versioned Markdown knowledge plus a task queue with atomic claims, per-space ACL, audit log and human approval, so Claude, ChatGPT and other agents can hand work to each other.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "memokar - brainy": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
