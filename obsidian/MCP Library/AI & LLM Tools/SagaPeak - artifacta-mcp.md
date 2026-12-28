---
type: mcp
category: AI & LLM Tools
name: SagaPeak/artifacta-mcp
repo: SagaPeak/artifacta-mcp
official: true
source: https://github.com/SagaPeak/artifacta-mcp
tags: [mcp, ai-llm-tools]
---

# SagaPeak/artifacta-mcp

> [!info] Small context
> Artifact store for agent outputs: persist, retrieve and share them across runs and sessions, with content-hash dedup and expiring share links.

- **Category:** [[00 - AI & LLM Tools Index]]
- **Source:** [SagaPeak/artifacta-mcp](https://github.com/SagaPeak/artifacta-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Knowledge & Memory

## What it does
Artifact store for agent outputs: persist, retrieve and share them across runs and sessions, with content-hash dedup and expiring share links.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "sagapeak - artifacta-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
