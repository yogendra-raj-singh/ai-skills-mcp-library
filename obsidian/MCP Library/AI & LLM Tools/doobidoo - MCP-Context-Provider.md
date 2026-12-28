---
type: mcp
category: AI & LLM Tools
name: doobidoo/MCP-Context-Provider
repo: doobidoo/MCP-Context-Provider
official: false
source: https://github.com/doobidoo/MCP-Context-Provider
tags: [mcp, ai-llm-tools]
---

# doobidoo/MCP-Context-Provider

> [!info] Small context
> Static server providing persistent tool-specific context and rules to AI models.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [doobidoo/MCP-Context-Provider](https://github.com/doobidoo/MCP-Context-Provider)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Static server providing persistent tool-specific context and rules to AI models.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "doobidoo - mcp-context-provider": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
