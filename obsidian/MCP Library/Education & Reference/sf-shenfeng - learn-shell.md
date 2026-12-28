---
type: mcp
category: Education & Reference
name: sf-shenfeng/learn-shell
repo: sf-shenfeng/learn-shell
official: false
source: https://github.com/sf-shenfeng/learn-shell
tags: [mcp, education-reference]
---

# sf-shenfeng/learn-shell

> [!info] Small context
> Self-hosted teaching OS for agents: courses, lessons, FSRS flashcards, graded exercises, real-time teaching sessions and teaching memory.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [sf-shenfeng/learn-shell](https://github.com/sf-shenfeng/learn-shell)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Self-hosted teaching OS for agents: courses, lessons, FSRS flashcards, graded exercises, real-time teaching sessions and teaching memory.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sf-shenfeng - learn-shell": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
