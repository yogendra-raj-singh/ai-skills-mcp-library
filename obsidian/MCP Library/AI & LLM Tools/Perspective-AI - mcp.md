---
type: mcp
category: AI & LLM Tools
name: Perspective-AI/mcp
repo: Perspective-AI/mcp
official: true
source: https://github.com/Perspective-AI/mcp
tags: [mcp, ai-llm-tools]
---

# Perspective-AI/mcp

> [!info] Small context
> Design Perspective AI conversation agents that replace static forms, analyze conversations, deploy embeds and automate follow-ups.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [Perspective-AI/mcp](https://github.com/Perspective-AI/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Conversational AI

## What it does
Design Perspective AI conversation agents that replace static forms, analyze conversations, deploy embeds and automate follow-ups.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "perspective-ai - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
