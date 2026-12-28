---
type: mcp
category: AI & LLM Tools
name: bodyegypt/lobbyvoices-mcp
repo: bodyegypt/lobbyvoices-mcp
official: true
source: https://github.com/bodyegypt/lobbyvoices-mcp
tags: [mcp, ai-llm-tools]
---

# bodyegypt/lobbyvoices-mcp

> [!info] Small context
> Tools from Lobby, an AI receptionist for small businesses: write phone scripts and IVR menus, generate ElevenLabs agent prompts and role-play calls.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [bodyegypt/lobbyvoices-mcp](https://github.com/bodyegypt/lobbyvoices-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Conversational AI

## What it does
Tools from Lobby, an AI receptionist for small businesses: write phone scripts and IVR menus, generate ElevenLabs agent prompts and role-play calls.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bodyegypt - lobbyvoices-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
