---
type: mcp
category: Notes & Knowledge
name: AgentModule/mcp
repo: AgentModule/mcp
official: false
source: https://github.com/AgentModule/mcp
tags: [mcp, notes-knowledge]
---

# AgentModule/mcp

> [!info] Small context
> Deterministic, vertical-specific knowledge bases for autonomous agents, including an ethics module mapped to the EU AI Act.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [AgentModule/mcp](https://github.com/AgentModule/mcp)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Deterministic, vertical-specific knowledge bases for autonomous agents, including an ethics module mapped to the EU AI Act.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agentmodule - mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
