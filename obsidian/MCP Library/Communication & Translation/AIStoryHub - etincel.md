---
type: mcp
category: Communication & Translation
name: AIStoryHub/etincel
repo: AIStoryHub/etincel
official: true
source: https://github.com/AIStoryHub/etincel
tags: [mcp, communication-translation]
---

# AIStoryHub/etincel

> [!info] Small context
> Deterministic local audit for AI writing tells (uniform paragraphs, stock transitions) plus a trainable voice layer so drafts sound closer to a real voice.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [AIStoryHub/etincel](https://github.com/AIStoryHub/etincel)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Deterministic local audit for AI writing tells (uniform paragraphs, stock transitions) plus a trainable voice layer so drafts sound closer to a real voice.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "aistoryhub - etincel": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
