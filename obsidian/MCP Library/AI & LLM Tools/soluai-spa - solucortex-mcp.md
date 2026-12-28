---
type: mcp
category: AI & LLM Tools
name: soluai-spa/solucortex-mcp
repo: soluai-spa/solucortex-mcp
official: true
source: https://github.com/soluai-spa/solucortex-mcp
tags: [mcp, ai-llm-tools]
---

# soluai-spa/solucortex-mcp

> [!info] Small context
> Technical memory for AI agents: recall a project's approved decisions, conventions and risks at task start and record lessons at the end.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [soluai-spa/solucortex-mcp](https://github.com/soluai-spa/solucortex-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Knowledge & Memory

## What it does
Technical memory for AI agents: recall a project's approved decisions, conventions and risks at task start and record lessons at the end.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "soluai-spa - solucortex-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
