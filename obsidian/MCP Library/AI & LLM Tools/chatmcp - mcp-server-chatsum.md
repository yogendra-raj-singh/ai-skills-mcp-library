---
type: mcp
category: AI & LLM Tools
name: chatmcp/mcp-server-chatsum
repo: chatmcp/mcp-server-chatsum
official: false
source: https://github.com/chatmcp/mcp-server-chatsum
tags: [mcp, ai-llm-tools]
---

# chatmcp/mcp-server-chatsum

> [!info] Small context
> Query and summarize your chat messages with AI prompts.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [chatmcp/mcp-server-chatsum](https://github.com/chatmcp/mcp-server-chatsum)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Query and summarize your chat messages with AI prompts.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "chatmcp - mcp-server-chatsum": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
